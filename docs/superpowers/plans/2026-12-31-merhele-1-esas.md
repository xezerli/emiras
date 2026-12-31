# Mərhələ 1 "Əsas" Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Servis qeydiyyatdan keçir, işçiləri daxil olur, hər kəs yalnız icazəsi olanı görür, servislərin məlumatı qarışmır, dəyişikliklər jurnala yazılır.

**Architecture:** Modul monolit: `Domain`, `Application`, `Infrastructure`, `Api` layihələri və ayrıca `web`. Servis ayrılması iki qatdadır: EF Core global filtri və PostgreSQL Row-Level Security. CQRS sadə handler sinifləri ilə, MediatR-siz.

**Tech Stack:** .NET 10, ASP.NET Core Web API, EF Core 10.0.16, Npgsql provider 10.0.4, ASP.NET Identity 10.0.16, EFCore.NamingConventions 10.0.1, PostgreSQL 16, xUnit v3, Next.js 16, React 19, TypeScript 5.9, Tailwind 4, shadcn/ui, TanStack Query 5.

**Spec:** `docs/superpowers/specs/2026-12-31-avtoservis-platformasi-design.md`

## Global Constraints

- `net10.0`; yalnız PostgreSQL; MediatR yoxdur.
- Hər servisə aid cədvəldə `tenant_id uuid not null` + RLS (`ENABLE` və `FORCE`).
- İstifadəçiyə görünən mətnlər azərbaycanca, `web/messages/az.json`-da; RU və EN əlavə oluna bilən olmalıdır.
- Kodda adlar ingiliscə; DB adları `snake_case`; API yolları `/api/v1/...`, kebab-case.
- Vaxt `timestamptz` (UTC) saxlanır, ekranda `Asia/Baku`; pul `numeric(18,2)`, valyuta AZN.
- API xətaları RFC 9457 `ProblemDetails`, `code` sahəsi ilə.
- Sirlər (JWT açarı, DB parolu) mühit dəyişənindən; repoda yoxdur.
- Testlər real PostgreSQL-də işləyir (`TEST_DB` mühit dəyişəni), in-memory provider yoxdur.

## Review Focus

1. Bağlantı hovuzunda əvvəlki sorğunun servis identifikatoru qalır → servissiz sorğu heç nə görməməlidir (Task 2).
2. İstifadəçi adında `İ/ı/ə` hərfləri → qeydiyyatda aydın xəta; latın adlarda böyük-kiçik hərf fərq etməməlidir (Task 3).
3. İki açıq tab eyni anda sessiyanı yeniləyir → istifadəçi sistemdən atılmamalıdır (Task 3).
4. İşdən çıxarılan işçinin hələ vaxtı bitməmiş tokeni → növbəti sorğuda 401 (Task 4).
5. Sahib özünü deaktiv edir və ya son "Sahib" rolunu götürür → 409 (Task 4).

## Faza sənədi: məlumat modeli

```mermaid
erDiagram
  TENANT ||--o{ BRANCH : has
  TENANT ||--o{ USER : has
  TENANT ||--o{ ROLE : has
  ROLE ||--o{ ROLE_PERMISSION : grants
  USER ||--o{ USER_ROLE : has
  ROLE ||--o{ USER_ROLE : used_in
  USER ||--o{ REFRESH_TOKEN : owns
  TENANT ||--o{ AUDIT_ENTRY : records
```

`tenants` cədvəlində RLS yoxdur (girişdə kod üzrə axtarılır), qalan hamısında var.

## Faza sənədi: API

| Metod və yol | İcazə |
|---|---|
| `POST /api/v1/tenants/register` | açıq |
| `POST /api/v1/auth/login`, `/auth/refresh`, `/auth/logout` | açıq |
| `GET /api/v1/auth/me` | daxil olmuş |
| `POST /api/v1/auth/2fa/setup`, `/auth/2fa/enable` | daxil olmuş |
| `GET /api/v1/users` | `users.view` |
| `POST /api/v1/users`, `PUT /api/v1/users/{id}` | `users.manage` |
| `GET /api/v1/roles`, `POST /api/v1/roles`, `PUT /api/v1/roles/{id}` | `roles.manage` |
| `GET /api/v1/audit?page=&entity=&userId=` | `audit.view` |

## Faza sənədi: ekranlar

Qeydiyyat → Giriş (servis kodu, istifadəçi adı, parol, lazım olsa 2FA kodu) → Ana səhifə (boş panel) → İşçilər → Rollar → Jurnal → Profil (2FA). Telefon (360 px) və planşetdə işləməlidir.

## Fayl quruluşu

```
src/AvtoServis.Domain/          Tenancy/, Identity/, Audit/
src/AvtoServis.Application/     Abstractions/, Tenancy/, Identity/, Audit/
src/AvtoServis.Infrastructure/  Persistence/ (AppDbContext, Migrations, interceptors), Identity/
src/AvtoServis.Api/             Endpoints/, Auth/, Program.cs
tests/AvtoServis.Tests/         Infrastructure/ (ApiFactory, DbFixture), modul testləri
web/                            src/app/, src/lib/, src/components/, messages/az.json
deploy/                         compose.yaml, backup.sh, README.md
```

---

### Task 1: Layihə karkası və test mühiti

**Files:** Create `AvtoServis.sln`, dörd `src` layihəsi, `tests/AvtoServis.Tests`, `Directory.Build.props` (`Nullable`, `TreatWarningsAsErrors`), `Directory.Packages.props`, `.editorconfig`, `.gitignore`.

**Interfaces:**
- Produces: `public partial class Program`; `ApiFactory : WebApplicationFactory<Program>`, `DbFixture` (hər test sinfi üçün boş baza yaradır, `ConnectionString` qaytarır).

- [ ] **Step 1:** `dotnet-sdk-10.0` quraşdır, PostgreSQL 16-nı işə sal, solution və layihələri yarat. Asılılıq istiqaməti: Api → Infrastructure → Application → Domain.
- [ ] **Step 2:** Uğursuz test yaz:
```csharp
[Fact] public async Task Health_returns_ok()
    => Assert.Equal(HttpStatusCode.OK, (await factory.CreateClient().GetAsync("/health")).StatusCode);
```
- [ ] **Step 3:** `dotnet test` → FAIL (404).
- [ ] **Step 4:** `/health` (DB yoxlaması ilə) əlavə et; `dotnet test` → PASS.
- [ ] **Step 5:** Commit: `chore: solution skeleton with health check`.

### Task 2: Servislərin ayrılması (tenancy)

**Files:** Create `Domain/Tenancy/{Tenant,Branch,ITenantOwned}.cs`, `Application/Abstractions/ITenantContext.cs`, `Infrastructure/Persistence/{AppDbContext,TenantConnectionInterceptor,RlsMigrationExtensions}.cs`, ilk migration; Test `Tenancy/IsolationTests.cs`.

**Interfaces:**
- Produces: `ITenantOwned { Guid TenantId { get; } }`; `ITenantContext { Guid? TenantId { get; } void Set(Guid id); }` (scoped); `AppDbContext`; `MigrationBuilder.EnableTenantRls(string table)`.
- `Tenant(Guid Id, string Code, string Name)`; `Code` unikaldır, `^[a-z0-9-]{3,30}$`.

- [ ] **Step 1:** Uğursuz testlər (iki servis, hər birinin bir filialı):
```csharp
[Fact] public async Task Query_returns_only_own_tenant()      // A konteksti -> yalnız A filialı
[Fact] public async Task Raw_sql_cannot_cross_tenants()       // A konteksti, "select * from branches" -> 1 sətir
[Fact] public async Task No_tenant_sees_nothing_after_pooled_use() // A sorğusu, sonra kontekstsiz -> 0 sətir
[Fact] public async Task Insert_for_other_tenant_is_rejected()     // B-nin tenant_id-si ilə insert -> PostgresException 42501
[Fact] public async Task App_role_cannot_bypass_rls()         // rolsuper=false, rolbypassrls=false
```
- [ ] **Step 2:** `dotnet test --filter IsolationTests` → FAIL.
- [ ] **Step 3:** Entity-lər, `ITenantOwned` üçün avtomatik global filtr və `TenantId` doldurulması. Interceptor hər bağlantı açılışında `set_config('app.tenant_id', @id, false)` çağırır, kontekst yoxdursa boş sətir. Siyasət: `tenant_id = nullif(current_setting('app.tenant_id', true), '')::uuid`, `USING` və `WITH CHECK`. İki DB rolu: `avto_migrator` (sxem), `avto_app` (yalnız DML).
- [ ] **Step 4:** Testlər → PASS.
- [ ] **Step 5:** Commit: `feat: tenant isolation with EF filters and RLS`.

### Task 3: Qeydiyyat, giriş, sessiya

**Files:** Create `Domain/Identity/{AppUser,RefreshToken}.cs`, `Application/Identity/{RegisterTenant,Login,Refresh,Logout}Handler.cs`, `Infrastructure/Identity/{TokenService,IdentityConfig}.cs`, `Api/Endpoints/AuthEndpoints.cs`; Test `Identity/AuthTests.cs`.

**Interfaces:**
- Consumes: `AppDbContext` (`IdentityUserContext<AppUser, Guid>`-dən törəyir), `ITenantContext`.
- Produces: `AppUser : IdentityUser<Guid>, ITenantOwned { string FullName; bool IsActive; }`; `record TokenPair(string AccessToken, string RefreshToken)`; JWT claim-ləri `sub`, `tid`, `sstamp`.
- `register {tenantCode, tenantName, fullName, userName, password}`; `login {tenantCode, userName, password, twoFactorCode?}` → `TokenPair`.

- [ ] **Step 1:** Uğursuz testlər:
```csharp
Register_then_login_returns_tokens
Same_username_allowed_in_two_tenants
Username_with_non_ascii_letters_is_rejected   // "İlqar" -> 400 code "username.invalid"; qayda ^[A-Za-z0-9._-]{3,32}$
Login_is_case_insensitive_for_username
Wrong_password_and_unknown_tenant_give_same_401   // code "auth.invalid"
Five_failures_lock_for_15_minutes
Refresh_rotates_token
Reusing_old_refresh_after_10s_revokes_family
Reusing_old_refresh_within_10s_is_401_but_family_survives
```
- [ ] **Step 2:** `dotnet test --filter AuthTests` → FAIL.
- [ ] **Step 3:** İndeks `(tenant_id, normalized_user_name)` unikal. Parol minimum 8. Access token 15 dəqiqə; refresh 30 gün, formatı `{tenantId}.{32 təsadüfi bayt, base64url}`, DB-də yalnız SHA-256. Auth yollarına IP üzrə limit: dəqiqədə 10.
- [ ] **Step 4:** Testlər → PASS.
- [ ] **Step 5:** Commit: `feat: tenant registration, login and refresh`.

### Task 4: Rollar, icazələr, işçilər

**Files:** Create `Domain/Identity/{Role,UserRole,Permissions}.cs`, `Application/Identity/{Users,Roles}/*Handler.cs`, `Api/Auth/PermissionFilter.cs`, `Api/Endpoints/{UserEndpoints,RoleEndpoints}.cs`; Test `Identity/PermissionTests.cs`.

**Interfaces:**
- Consumes: Task 3 token və `AppUser`.
- Produces: `static class Permissions { UsersView="users.view", UsersManage="users.manage", RolesManage="roles.manage", AuditView="audit.view" }`; `RouteHandlerBuilder.RequirePermission(string code)`; `GET /auth/me` → `{id, fullName, tenantName, permissions[]}`.
- Rol şablonları (qeydiyyatda yaranır): Sahib (hamısı, dəyişdirilmir), Menecer (`users.view`, `audit.view`), Qəbulçu, Usta, Anbardar, Kassir (hələlik boş).

- [ ] **Step 1:** Uğursuz testlər:
```csharp
User_without_permission_gets_403
Custom_role_grants_permission_without_code_change
Deactivated_user_token_is_401_on_next_request
Password_reset_by_manager_invalidates_old_token
Deactivating_or_demoting_last_owner_is_409      // code "user.last_owner"
Non_owner_cannot_assign_owner_role              // 403
Tenant_A_cannot_update_tenant_B_user            // 404
```
- [ ] **Step 2:** `dotnet test --filter PermissionTests` → FAIL.
- [ ] **Step 3:** İcazə, `IsActive` və `sstamp` hər sorğuda DB-dən yoxlanır (tokenə icazə yazılmır).
- [ ] **Step 4:** Testlər → PASS.
- [ ] **Step 5:** Commit: `feat: roles, permissions and staff management`.

### Task 5: Audit jurnalı və 2FA

**Files:** Create `Domain/Audit/AuditEntry.cs`, `Infrastructure/Persistence/AuditSaveChangesInterceptor.cs`, `Api/Endpoints/{AuditEndpoints,TwoFactorEndpoints}.cs`; Test `Audit/AuditTests.cs`, `Identity/TwoFactorTests.cs`.

**Interfaces:**
- Produces: `AuditEntry(Guid Id, Guid TenantId, Guid? UserId, DateTimeOffset At, string Entity, string EntityId, string Action, JsonDocument Changes)`; səhifə ölçüsü 50.

- [ ] **Step 1:** Uğursuz testlər:
```csharp
Creating_user_writes_audit_with_actor
Update_records_old_and_new_values
Secrets_never_appear_in_changes     // PasswordHash, SecurityStamp, TokenHash, authenticator key yoxdur
App_role_cannot_update_or_delete_audit   // PostgresException 42501
Enabled_2fa_requires_code_at_login       // code "auth.2fa_required"
Recovery_code_works_once
```
- [ ] **Step 2:** `dotnet test --filter "AuditTests|TwoFactorTests"` → FAIL.
- [ ] **Step 3:** Interceptor eyni tranzaksiyada yazır; `audit_entries` üçün `avto_app`-a yalnız `SELECT, INSERT`. 2FA — Identity TOTP, 10 bərpa kodu.
- [ ] **Step 4:** Testlər → PASS.
- [ ] **Step 5:** Commit: `feat: audit log and two-factor login`.

### Task 6: Veb karkas

**Files:** Create `web/` (Next.js App Router): `src/app/{register,login}/page.tsx`, `src/app/(app)/{layout,page}.tsx`, `src/app/(app)/{users,roles,audit,profile}/page.tsx`, `src/lib/{api,auth,i18n}.ts`, `messages/az.json`; Test `src/lib/api.test.ts`, `e2e/auth.spec.ts`.

**Interfaces:**
- Consumes: yuxarıdakı API cədvəli.
- Produces: `api<T>(path: string, init?: RequestInit): Promise<T>` (401-də bir dəfə refresh edib təkrarlayır); `useMe()`; `t(key: string): string`.

- [ ] **Step 1:** Uğursuz test (Vitest): paralel iki 401 → `/auth/refresh` yalnız bir dəfə çağırılır. Tablar arası `navigator.locks`.
- [ ] **Step 2:** `npm test` → FAIL. `api.ts`-i yaz → PASS. Refresh token `httpOnly` cookie-də: Next route handler vasitəçi olur.
- [ ] **Step 3:** Uğursuz e2e (Playwright, `--trace off`): qeydiyyat → giriş → işçi yarat → o işçi ilə gir → "Jurnal" menyusu görünmür; 360 px-də üfüqi sürüşmə yoxdur.
- [ ] **Step 4:** Ekranları yaz; `npm run e2e -- --trace off` → PASS.
- [ ] **Step 5:** Commit: `feat: web shell with login, staff, roles and audit screens`.

### Task 7: Quraşdırma və ehtiyat nüsxə

**Files:** Create `deploy/{compose.yaml,Dockerfile.api,Dockerfile.web,.env.example,backup.sh,restore.sh,README.md}`, `.github/workflows/ci.yml`.

**Interfaces:**
- Consumes: bütün əvvəlki task-lar.

- [ ] **Step 1:** Compose: `db`, `api`, `web`, birdəfəlik `migrate`. README azərbaycanca, addım-addım.
- [ ] **Step 2:** `backup.sh`: `pg_dump -Fc`, `BACKUP_PASSPHRASE` ilə şifrələmə, 30 gün saxlama. `restore.sh` boş bazaya bərpa edir.
- [ ] **Step 3:** Yoxla: `docker compose up -d` → `curl -f localhost:8080/health` 200; backup → restore → sətir sayları eynidir. Docker daemon mühitdə işləmirsə, bunu açıq yaz və yoxlanmamış say.
- [ ] **Step 4:** CI: `dotnet test` (postgres service), `npm test`, `npm run build`.
- [ ] **Step 5:** Commit: `chore: deployment, backup and CI`.
