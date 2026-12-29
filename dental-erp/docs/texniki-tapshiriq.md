# Texniki tapşırıq: DentaCore stomatoloji klinika ERP (hazırlanmış hissə)

| | |
|---|---|
| **Sənəd** | Texniki tapşırıq (TZ), retrospektiv: **artıq qurulmuş sistemin** tələbləri və qəbul meyarları |
| **Məhsul** | DentaCore: multi-tenant stomatoloji klinika ERP (SaaS və lokal server) |
| **Versiya / tarix** | 1.0 / 2026-12-29 |
| **Əsas** | `ccr-03be6045-ft6j55` branch-ı, commit `dad9c60` (PR #1) |
| **Dil** | Azərbaycan dili (UI və sənədlər) |
| **Əlaqəli sənədlər** | [STATUS](STATUS.md) (real vəziyyət), [01-architecture](01-architecture.md), [02-database-design](02-database-design.md), [03-api-specification](03-api-specification.md), [08-testing](08-testing.md), [09-deployment](09-deployment.md), [adr/](adr/README.md), [guides/](README.md) |

## 0. Bu sənədin təyinatı və oxunma qaydası

Bu TZ **sıfırdan layihə tapşırığı deyil**: o, indiyə qədər hazırlanmış sistemin **nəyi etməli olduğunu** (tələblər) və **bunun necə qəbul olunduğunu** (qəbul meyarları, sübut) təsvir edir. Məqsəd: (1) sifarişçi və komanda hazırlananın dəqiq həcmini eyni cür başa düşsün; (2) hər tələbin yanında doğrulanma sübutu olsun; (3) **qurulmayanlar** (bölmə 14) gizlədilməsin; (4) növbəti mərhələlərin tapşırığı bu sənəd üzərində qurulsun.

**Status işarələri** (hər tələbin yanında):

| İşarə | Mənası |
|---|---|
| ✅ | Həyata keçirilib və avtomatik test və ya canlı stack-də yoxlama ilə təsdiq olunub |
| ⚠️ | Qismən həyata keçirilib və ya yalnız bir qatda var (məs. server var, UI yoxdur); boşluq göstərilib |
| ❌ | Planlaşdırılıb, **qurulmayıb** |

**Tələb nömrələri:** `FR-…` funksional, `NFR-…` qeyri-funksional, `INT-…` inteqrasiya/hadisə, `OPS-…` istismar. Nömrələr sabitdir: növbəti sənədlər onlara istinad edə bilər.

**Ölçmə qeydi.** Test saylarını bu TZ-nin yazıldığı gündən əvvəlki **son tam işə salınmada** (bu layihənin əvvəlki sessiyası) ölçdüm; konteyner sonra dəyişib və bu TZ üçün testlər **yenidən işlədilməyib**. Rəqəmlər bölmə 12-dədir.

---

## 1. Ümumi məlumat

### 1.1 Məqsəd

Stomatoloji klinikanın gündəlik işini bir sistemdə birləşdirmək: pasiyent qeydiyyatı → qəbul təqvimi → klinik qeyd → faktura və ödəniş → hesabat. Sistem həm **bulud (SaaS, çox klinika)**, həm də **lokal server (tək klinika)** kimi işləməlidir; PHI (sağlamlıq məlumatları) qorunmalı, hər əməliyyat izlənilməlidir.

### 1.2 Hazırkı həcm (qısa)

Pilot üçün **işləyən vertikal kəsik** hazırdır: giriş, istifadəçi və rol idarəsi, pasiyent, qəbul, klinik qeyd, faktura/kassa, audit, canlı bildiriş, axtarış, offline-sinxronizasiya serveri, Azərbaycan dilində veb UI, deploy artefaktları və CI. Geniş ERP-nin qalan modulları (laboratoriya, anbar, mühasibatlıq, HR, CRM, mobil və desktop klientlər, AI və s.) **hələ yazılmayıb** (bölmə 14).

### 1.3 Deploy modelləri

| Model | Tenant həlli | Qeyd |
|---|---|---|
| Bulud (SaaS) | Subdomen (`klinika.dentacore.app`), `Tenancy__BaseDomain` | Hər klinika ayrı PostgreSQL sxemi |
| Lokal server | `Tenancy__FixedTenant` (host/`X-Tenant` nəzərə alınmır) | Tək klinika; eyni kod, eyni miqrasiyalar |
| Dev/test | `X-Tenant` başlığı (`Tenancy__AllowTenantHeader=true`) | İstehsalda **söndürülür** |

### 1.4 Texnologiya yığını

| Qat | Seçim |
|---|---|
| Backend | .NET 9 (SDK `global.json` 9.0.100, `latestMajor` roll-forward), ASP.NET Core minimal API, EF Core 9 + Npgsql 9 (snake_case), FluentValidation, öz yüngül `ISender` pipeline-ı (MediatR **yoxdur**) |
| API gateway | YARP (`Yarp.ReverseProxy`) |
| Məlumat | PostgreSQL 16 (sxem-per-tenant), Redis (könüllü keş), Elasticsearch 8.11 (könüllü axtarış) |
| Mesajlaşma | RabbitMQ (`RabbitMQ.Client`), transactional outbox + inbox (MassTransit **yoxdur**) |
| Real vaxt | ASP.NET Core SignalR (`/hubs/notifications`) |
| Veb | Next.js 16 (App Router, istehsal build), React 19, TanStack Query, tipli API klienti (`openapi-fetch`, OpenAPI-dən generasiya), öz Design System paketi, BFF auth route-ları |
| Kontrakt | OpenAPI 3.1 (`api/openapi.yaml`), Redocly lint |
| Deploy | Docker, docker-compose, Helm, GitHub Actions (ci, codeql, release), OpenTelemetry (opt-in), Prometheus qaydaları, Grafana |

Qərar əsasları: [adr/](adr/README.md) (9 ADR; ilkin planın MediatR, MassTransit və event-sourcing bəndləri **tətbiq olunmayıb**).

### 1.5 Əhatə

**Daxildir** (bölmə 5–9): kimlik doğrulama və icazə, tenant izolyasiyası, istifadəçi və rol idarəsi, pasiyent, qəbul, klinik, maliyyə, audit, axtarış, dashboard, real vaxt, offline sinxronizasiya (server tərəfi), veb UI, deploy və monitorinq artefaktları, testlər, sənədlər.

**Daxil deyil** (bölmə 14): mobil/desktop klientlər, laboratoriya, rentgen, HR/əmək haqqı, mühasibatlıq, CRM/marketinq, anbar, sığorta, e-qaimə, ödəniş şlüzləri, SMS/e-poçt göndərişi, AI modulları, çoxdilli UI.

---

## 2. Terminlər

| Termin | Mənası |
|---|---|
| Tenant | Bir klinika (təşkilat); öz PostgreSQL sxemi `t_<slug>` |
| PHI / PII | Sağlamlıq / şəxsi məlumat (telefon, e-poçt, FİN, klinik qeydlər) |
| Scope | İcazənin əhatəsi: `own` (öz), `branch` (filial), `tenant` (bütün klinika) |
| Blind index | Şifrəli sahə üzərində dəqiq axtarış üçün HMAC-SHA256 heşi |
| Outbox / inbox | Hadisənin DB tranzaksiyası ilə birlikdə yazılması / təkrar emalın qarşısı |
| BFF | Next.js server route-ları (`/api/session/*`): refresh token-i httpOnly cookie-də saxlayır |
| ETag / If-Match | Optimistik paralellik: `rowVersion`, uyğunsuzluqda 412 |
| FDI | Diş nömrələmə sistemi (odontoqram) |

---

## 3. İstifadəçilər və rollar

### 3.1 Rol modeli (FR-AUTHZ)

| № | Tələb | Status |
|---|---|---|
| FR-AUTHZ-01 | İcazə iki oxdadır: **nə** (`resurs:əməl`) və **harada** (`own` < `branch` < `tenant`); pul əməliyyatlarında əlavə **məbləğ limiti** (`max_amount`) | ✅ |
| FR-AUTHZ-02 | Yoxlama **serverdə**, hər əmr/sorğudan əvvəl (`IRequiresAccess`); UI menyusu yalnız rahatlıqdır | ✅ |
| FR-AUTHZ-03 | Başqa filialın/tenant-ın qeydi **404** qaytarır (varlığı sızmır) | ✅ |
| FR-AUTHZ-04 | İcazəsiz cəhd auditə `permission.denied` kimi yazılır | ✅ |
| FR-AUTHZ-05 | Avtorizasiyasız marşrutların siyahısı testdə dəqiq sabitlənib (default-deny); yeni açıq endpoint testi qırır | ✅ |

### 3.2 İcazə kodları

`patient:read`, `patient:write`, `patient:export`, `patient:read_sensitive`, `appointment:read`, `appointment:write`, `clinical:read`, `clinical:write`, `prescription:write`, `invoice:read`, `invoice:write`, `payment:write`, `invoice:refund`, `report:read`, `user:manage`, `settings:manage`, `audit:read`.

### 3.3 Sistem rolları (susmaya görə)

| Rol | Susmaya görə icazələr |
|---|---|
| `director`, `clinic_admin` | **Hamısı**, scope `tenant`. **Redaktə olunmur**, `user:manage` yalnız bunlardadır |
| `reception` | `patient:read/write`, `appointment:read/write`, `invoice:read`, `payment:write` (hamısı `branch`); `patient:read_sensitive` (`branch`) |
| `doctor` | `patient:read`, `appointment:read`, `clinical:read/write`, `prescription:write`, `invoice:read` (hamısı `own`); `patient:read_sensitive` (`own`) |
| `cashier` | `invoice:read/write`, `payment:write`, `invoice:refund` (`branch`); refund limiti `0` (geri qaytara bilməz) |
| `manager`, `hygienist`, `lab`, `radiology`, `finance` | **Boş**: susmaya görə heç bir icazə yoxdur; idarəçi `/roles` ekranından təyin edir ⚠️ (hazır şablon yoxdur) |

---

## 4. Ümumi (kəsişən) tələblər

### 4.1 Kimlik doğrulama və sessiya (FR-AUTH)

| № | Tələb | Qəbul meyarı | Status |
|---|---|---|---|
| FR-AUTH-01 | E-poçt + parol girişi. Səhv parol və olmayan e-poçt **eyni** cavab (`401 auth.invalid_credentials`), vaxt fərqi yoxdur (dummy hash) | İnteqrasiya testi eyni kod və status; sabit vaxtlı yoxlama | ✅ |
| FR-AUTH-02 | JWT **RS256**, access token 600 s; claim-lər: `sub`, `tid`, `role`, `perm` (`kod@scope`), `branch` | Test token-i RS256, ≤10 dəq., `tid` = tenant id | ✅ |
| FR-AUTH-03 | Refresh token (7 gün) **rotasiya olunur**; istifadə olunmuş token təkrar təqdim olunarsa **bütün ailə ləğv** olunur və hadisə yazılır | Unit + inteqrasiya (paralel iki sorğudan yalnız biri qalib) | ✅ |
| FR-AUTH-04 | Açıq refresh token saxlanmır, yalnız SHA-256 heşi | DB testi: heş 32 bayt, açıq mətndən fərqli | ✅ |
| FR-AUTH-05 | Parol **Argon2id** (m=19 MiB, t=2, p=1), hər parolun öz duzu | Unit | ✅ |
| FR-AUTH-06 | 5 ardıcıl uğursuz cəhd → hesab 15 dəq. bloklanır (`423 auth.account_locked`), düzgün parolla da | İnteqrasiya | ✅ |
| FR-AUTH-07 | İstifadəçi üzrə IP icazə siyahısı (`allowed_ips`, CIDR); boşdursa məhdudiyyət yoxdur | Unit (`IsIpAllowed`) | ✅ |
| FR-AUTH-08 | Çıxış refresh token ailəsini ləğv edir; ləğv olunmuş token işləmir | API bələdçisi nümunəsi + e2e | ✅ |
| FR-AUTH-09 | **Öz parolunu dəyişmək** (`POST /v1/auth/change-password`): cari parol tələb olunur (yanlış → `422 auth.current_password_incorrect`, `401` yox); **yanlış cəhd giriş cəhdi sayılır** (5-dən sonra bloklanır); yeni parol ≥10 simvol, hərf+rəqəm, cariyə bərabər deyil; uğur → bütün sessiyalar ləğv, audit `user.password.change` (parol yazılmır) | 2 inteqrasiya testi + 3 mutasiya, 1 e2e, API bələdçisi | ✅ |
| FR-AUTH-10 | İki mərhələli doğrulama (TOTP): sütunlar və giriş cavabı (`202` + challenge) var, **təsdiq endpoint-i yoxdur**: 2FA aktiv hesab girə bilmir | — | ⚠️ |
| FR-AUTH-11 | JWKS/açar rotasiyası, "parolu unutdum", e-poçt dəvəti | — | ❌ |
| FR-AUTH-12 | Brute-force qorunması: Gateway-də `/v1/auth/*` üçün IP başına 30/dəq (konfiqurasiya olunur), cavab `429` + `Retry-After` | Gateway inteqrasiya testi | ✅ |

### 4.2 Multi-tenancy (FR-TEN)

| № | Tələb | Status |
|---|---|---|
| FR-TEN-01 | Hər tenant ayrı PostgreSQL sxemi (`t_<slug>`); `NpgsqlDataSource` sorğu başına `search_path` ilə bağlanır; `platform` sxemi ümumi (`plans`, `tenants`, `tenant_domains`, `licenses`, `login_directory`) | ✅ |
| FR-TEN-02 | Tenant host-dan (subdomen) və ya `FixedTenant`-dan; `X-Tenant` **yalnız** dev/test-də; Gateway xaricdən gələn `X-Tenant` və `X-Forwarded-*`-i təmizləyir | ✅ |
| FR-TEN-03 | **Tenant claim guard:** token başqa tenant-ın host-unda işləmir (`tenant.mismatch`) | ✅ |
| FR-TEN-04 | Elasticsearch indeksləri tenant üzrə ayrıdır; hadisə zərfində tenant slug-ı var, consumer yoxlayır | ✅ |
| FR-TEN-05 | Bütün tenant-lar **eyni DB rolu** ilə işləyir; sxem sərhədi tətbiq qatındadır, PostgreSQL rol/RLS ilə ikinci qat **yoxdur** (RLS yalnız `platform.login_directory`-də) | ⚠️ |

### 4.3 PHI və məxfilik (FR-PRIV)

| № | Tələb | Status |
|---|---|---|
| FR-PRIV-01 | Telefon, e-poçt, FİN **AES-256-GCM** ilə sahə səviyyəsində şifrələnir; dəqiq axtarış üçün **HMAC-SHA256 blind index** | ✅ |
| FR-PRIV-02 | API cavabında bu sahələr **default maskalı** (telefon: ilk 4 və son 2 simvol açıq, `a***@domen`, FİN: `***` + son 2 simvol); açmaq üçün `patient:read_sensitive` + `reveal=true`, hər açılış auditdə | ✅ |
| FR-PRIV-03 | PHI cavabları `Cache-Control: no-store` | ✅ |
| FR-PRIV-04 | UI-da açıq məlumat 30 s-dən sonra avtomatik maskalanır | ✅ |
| FR-PRIV-05 | Log-lar PHI daşımır: `Microsoft.AspNetCore` səviyyəsi ≥ Warning (Architecture testi yoxlayır), JSON log | ✅ |
| FR-PRIV-06 | OTel Collector `url.query`, `db.statement` və s. atributları silir | ⚠️ (konfiqurasiya validasiya olunub, davranış ayrıca sınanmayıb) |
| FR-PRIV-07 | **Klinik məzmun** (SOAP qeydləri, allergiya, diaqnoz, odontoqram, resept) sahə səviyyəsində **şifrələnmir** | ❌ |
| FR-PRIV-08 | PII/JWT açar rotasiyası; pasiyent anonimləşdirmə/silmə; məlumat ixracı; razılıq (consent) imzalama iş axını; saxlama müddəti siyasəti | ❌ |

### 4.4 Audit (FR-AUD)

| № | Tələb | Status |
|---|---|---|
| FR-AUD-01 | `audit_log` **append-only** (DB trigger-i dəyişməni/silməni qadağan edir), hər sətir əvvəlkinin heşini (`prev_hash`) daşıyır, aylıq partisiya | ✅ |
| FR-AUD-02 | Audit yazılmasa əməliyyat uğursuz olur (fail-closed) | ✅ |
| FR-AUD-03 | Auditə düşən əməliyyatlar: pasiyent yaratma/dəyişmə/silmə/axtarış/oxu (maskalı və maskasız ayrı), allergiya, qəbul əməliyyatları, klinik qeyd oxu/yenilə/imza, faktura, ödəniş, refund, smen, resept, istifadəçi/rol idarəsi (`user.*`, `role.permissions.set`), parol dəyişmə, sync push, auditə baxış | ✅ |
| FR-AUD-04 | Audit axtarışı: `GET /v1/admin/audit` (`audit:read`, tenant scope), Elasticsearch-də aylıq indeks; oxumaq özü audit olunur | ✅ (ES testləri CI-də işləyir; bu mühitdə ES olmadan atlanır) |
| FR-AUD-05 | Zəncir bütövlüyü yoxlayıcısı (`IAuditChainVerifier`) | ✅ |
| FR-AUD-06 | Audit yazısı detalları (dəyişən məzmun) saxlamır: yalnız kim/nə/nə vaxt/hansı obyekt | ✅ (dizayn qərarı) |

### 4.5 API ümumi qaydaları (FR-API)

| № | Tələb | Status |
|---|---|---|
| FR-API-01 | Xətalar **RFC 9457** `application/problem+json`, sabit maşın kodu `code` (`patient.duplicate`, `billing.overpayment` və s.) | ✅ (`traceId` və sahə üzrə `errors` sxemdə var, **doldurulmur**) |
| FR-API-02 | Cursor pagination (`cursor`, `limit` ≤100) | ✅ |
| FR-API-03 | Optimistik paralellik: `ETag`/`If-Match` (`428` başlıq yoxdur, `412` uyğunsuzluq) pasiyent və digər yenilənə bilən resurslarda | ✅ |
| FR-API-04 | `Idempotency-Key` **yalnız ödəniş və refund-da** (məcburi, DB-də əbədi unikal); digər yaratma əməliyyatlarında nəzərə alınmır | ⚠️ (kontrakt və sənəd bu faktı göstərir) |
| FR-API-05 | `/health` (canlılıq), `/health/ready` (DB hazırlığı) | ✅ |
| FR-API-06 | Sürət limiti IP başına (`/v1/auth/*` 30/dəq, qalanı 600/dəq); `RateLimit-*` başlıqları və istifadəçi başına limit **yoxdur** | ⚠️ |
| FR-API-07 | OpenAPI 3.1 kontraktı lint olunur; UI tipləri ondan generasiya olunur və CI fərqi qadağan edir | ✅ |
| FR-API-08 | Kontrakt və real davranış arasındakı **bilinən fərqlər** [api-guide §9](guides/api-guide.md#9-openapi-ilə-real-davranış-arasındakı-fərqlər)-da sadalanıb | ✅ |

---

## 5. Funksional tələblər: kimlik, istifadəçi və təşkilat

### 5.1 İstifadəçi və rol idarəsi (FR-ADM) — `user:manage` tələb edir

| № | Tələb | Qəbul meyarı | Status |
|---|---|---|---|
| FR-ADM-01 | İstifadəçi yaratma (`POST /v1/users`): e-poçt, ad, ilkin parol (idarəçi verir), 1–10 rol (hər biri üçün könüllü `branchId`; boş = bütün filiallar) | Token-də rol/icazə və `branch` claim; e-poçt şifrəli; `409 user.email_exists`; zəif parol, naməlum rol/filial → `422` | ✅ |
| FR-ADM-02 | Siyahı (`GET /v1/users`): ada görə, cursor, `status=active\|locked\|disabled`; e-poçt **maskalı** | İnteqrasiya (səhifələmə, yanlış cursor `422`) | ✅ |
| FR-ADM-03 | Ad dəyişmə (`PATCH /v1/users/{id}`) | İnteqrasiya | ✅ |
| FR-ADM-04 | Rolları əvəz etmə (`PUT /v1/users/{id}/roles`); istifadəçinin sessiyaları bağlanır | Köhnə refresh `401`; yeni icazə növbəti girişdə | ✅ |
| FR-ADM-05 | Söndürmə/açma (`/disable`, `/enable`); söndürmə sessiyaları ləğv edir (`403 auth.account_disabled`); açma müvəqqəti bloku də təmizləyir | İnteqrasiya | ✅ |
| FR-ADM-06 | Parol sıfırlama (`/reset-password`): sessiyalar ləğv, audit parolu daşımır | İnteqrasiya | ✅ |
| FR-ADM-07 | **Özünü kilidləmə qorunması:** öz hesabını söndürmək və öz rolunu dəyişmək qadağandır (`403 user.self_change`) | İnteqrasiya + mutasiya | ✅ |
| FR-ADM-08 | Rolları və icazələri oxuma (`GET /v1/roles`) və rolun icazələrini **tam əvəz** etmə (`PUT /v1/roles/{kod}/permissions`) | İnteqrasiya | ✅ |
| FR-ADM-09 | `director` və `clinic_admin` dəyişmir (`409 role.protected`); `user:manage` başqa rola verilə bilməz (`422 role.permission_not_assignable`, icazə genişləndirmə qorunması); naməlum icazə/scope/mənfi limit/təkrar `422` | İnteqrasiya + 4 mutasiya | ✅ |
| FR-ADM-10 | Filialların siyahısı (`GET /v1/branches`) istifadəçiyə filial təyin etmək üçün | İnteqrasiya | ✅ |
| FR-ADM-11 | Rol dəyişikliyi mövcud access token-ə ən çox 10 dəq. sonra çatır (sənədləşdirilib) | — | ✅ (məlum məhdudiyyət) |
| FR-ADM-12 | Filial/otaq yaratma və redaktə (API və UI), bir istifadəçinin müxtəlif rolları üçün ayrı filiallar (UI), dəvət e-poçtu, hazır rol şablonları | — | ❌ |

---

## 6. Funksional tələblər: klinik iş axını

### 6.1 Pasiyent (FR-PAT)

| № | Tələb | Qəbul meyarı | Status |
|---|---|---|---|
| FR-PAT-01 | Qeydiyyat (`POST /v1/patients`): ad, soyad, ata adı, doğum tarixi, cins (`M/F/O`), telefon (E.164-ə normallaşdırılır, `994` susmaya görə), e-poçt, FİN, ünvan, kanal, marketinq razılığı | Unit + inteqrasiya + e2e | ✅ |
| FR-PAT-02 | **Dublikat aşkarı:** eyni telefon/FİN heşi → `409 patient.duplicate`; ailə üzvü üçün `confirmDuplicate=true`; mövcud pasiyentin id-si yalnız onu görməyə haqqı olana açıqlanır | İnteqrasiya + e2e | ✅ |
| FR-PAT-03 | Axtarış: Elasticsearch (ad sahələri, kart №), **ES əlçatmaz (503) olanda SQL-ə keçid**; əlaqə məlumatı və qeydlər indeksləşmir | İnteqrasiya + e2e | ✅ |
| FR-PAT-04 | Telefon/FİN üzrə UI axtarışı ES olmadan etibarlı deyil | — | ⚠️ |
| FR-PAT-05 | Kart (`GET /{id}`), dəyişmə (`PATCH`, `If-Match`), yumşaq silmə (`DELETE`) | İnteqrasiya | ✅ |
| FR-PAT-06 | Tibbi profil (`/medical-profile`), allergiya əlavə etmə (`/allergies`, ağırlıq: yüngül/orta/ağır/anafilaksiya); ağır allergiya kartda qırmızı xəbərdarlıq | Unit + inteqrasiya + UI testi | ✅ |
| FR-PAT-07 | Filial scope-u: `branch` icazəsi olan istifadəçi başqa filialın pasiyentini görmür/yazmır | İnteqrasiya | ✅ |
| FR-PAT-08 | Sənəd yükləmə, razılıq imzası, sığorta polisi, ailə əlaqələri üçün **cədvəllər** var (T003), API/UI **yoxdur** | — | ❌ |

### 6.2 Qəbul və təqvim (FR-SCH)

| № | Tələb | Qəbul meyarı | Status |
|---|---|---|---|
| FR-SCH-01 | Qəbul yaratma (`POST /v1/appointments`): filial, pasiyent, həkim, başlama/bitmə, səbəb; xatırlatma planı yaranır | İnteqrasiya | ✅ |
| FR-SCH-02 | **Üst-üstə düşmə qadağası:** həkim üzrə və otaq üzrə; `409 appointment.overlap` + `alternativeSlots`; bitişik vaxt icazəlidir | İnteqrasiya | ✅ |
| FR-SCH-03 | **Paralel 10 sorğu eyni slot üçün → tam 1 qəbul** (advisory lock), qalanı `409`; uduzanların xatırlatma/outbox yazıları geri qaytarılır | İnteqrasiya (flake müşahidəsi: bölmə 12.4) | ✅ |
| FR-SCH-04 | Boş slotlar (`GET /availability`) həkimin iş cədvəlinə görə | İnteqrasiya | ✅ |
| FR-SCH-05 | Status maşını: `booked → checked_in → in_progress → completed`; `cancelled`, `no_show`, `rescheduled`; əməliyyatlar `check-in`, `cancel`, `no-show`, `PATCH` | Unit + e2e | ✅ |
| FR-SCH-06 | Növbə bileti (`GET /queue`, `POST /queue/{id}/call`), gözləmə siyahısı (`POST /waitlist`) | İnteqrasiya | ✅ |
| FR-SCH-07 | No-show hadisəsi consumer ilə emal olunur (`NoShowConsumer`) | Workers inteqrasiya | ✅ |
| FR-SCH-08 | Təkrarlanan qəbullar, məzuniyyət (`time_off`) üçün cədvəllər var, API/UI **yoxdur** | — | ❌ |
| FR-SCH-09 | Xatırlatmanın **göndərilməsi** (SMS/e-poçt/WhatsApp) | — | ❌ (yalnız plan yazılır) |

### 6.3 Klinik (FR-CLN)

| № | Tələb | Qəbul meyarı | Status |
|---|---|---|---|
| FR-CLN-01 | Vizit açma/bağlama (`POST /visits`, `/visits/{id}/close`), pasiyentin vizit siyahısı | Unit + inteqrasiya | ✅ |
| FR-CLN-02 | Odontoqram: diş vəziyyəti (FDI nömrəsi) yazma və **dişin tarixçəsi** | Unit + inteqrasiya | ✅ |
| FR-CLN-03 | Müalicə planı: yaratma, maddələr, maddənin icrası (`/items/{id}/perform`); plan statusları `planned/scheduled/done/cancelled` | Unit + inteqrasiya | ✅ |
| FR-CLN-04 | Klinik qeyd (SOAP): yaratma, yeniləmə, **imzalama**; imzalanmış qeyd dəyişmir (`409 clinical.note_signed`), düzəliş **əlavə qeyd (addendum)** ilə | Unit + inteqrasiya | ✅ |
| FR-CLN-05 | Resept: **allergiya yoxlaması**; ziddiyyət varsa `422 prescription.allergy_conflict` ilə bloklanır, həkim səbəblə (`OverrideReason`) **override** edə bilər (audit `prescription.allergy_override`; maddənin adı auditə yazılmır, yalnız sayı) | İnteqrasiya | ✅ |
| FR-CLN-06 | Prosedur kodları siyahısı (`GET /procedure-codes`) | İnteqrasiya | ✅ |
| FR-CLN-07 | İcra olunmuş prosedur → **qaralama faktura** (`ProcedurePerformedConsumer`) | Workers inteqrasiya | ✅ |
| FR-CLN-08 | Perio-çart, rentgen/şəkil, laboratoriya sifarişi, müalicə planının təklif/qəbul/rədd axını (UI) | Cədvəl var (`perio_charts`), API/UI yoxdur və ya qismən | ❌ |

### 6.4 Maliyyə (FR-BIL)

| № | Tələb | Qəbul meyarı | Status |
|---|---|---|---|
| FR-BIL-01 | Qiymət siyahısı (`GET/POST /v1/services`, `PUT /{id}`) | Unit + inteqrasiya | ✅ |
| FR-BIL-02 | Faktura: yaratma (qaralama), maddələr, **verilmə** (`/issue`), **ləğv** (`/void`); statuslar `draft, issued, partially_paid, paid, void, refunded` | Unit + inteqrasiya + e2e | ✅ |
| FR-BIL-03 | Ödəniş (`POST /invoices/{id}/payments`): üsul (nağd/kart), məbləğ; `Idempotency-Key` **məcburi**; eyni açar → **eyni nəticə, ikinci ödəniş yaranmır** | Canlı stack: 88 yoxlama; inteqrasiya | ✅ |
| FR-BIL-04 | **Artıq ödəniş qadağası:** qalıqdan çox → `422 billing.overpayment` + `balance`; UI sorğunu serverə göndərmədən dayandırır | İnteqrasiya + e2e | ✅ |
| FR-BIL-05 | Ödənişlər **dəyişməzdir** (silmək/redaktə yoxdur; trigger); düzəliş = əks əməliyyat (refund) | DB testi | ✅ |
| FR-BIL-06 | Refund (`POST /payments/{id}/refund`): `invoice:refund` + məbləğ limiti (`max_amount`); kassirin susmaya görə limiti 0 | İnteqrasiya | ✅ |
| FR-BIL-07 | Kassa smeni: açma, cari smen, bağlama; nağd ödəniş və nağd refund üçün faktura filialında açıq smen lazımdır (`422 billing.shift_required`, `billing.shift_branch_mismatch`, `409 billing.shift_closed`) | İnteqrasiya + e2e | ✅ |
| FR-BIL-08 | Faktura hadisələri (`invoice-issued/voided`, `payment-received/refunded`) outbox ilə yayımlanır | İnteqrasiya | ✅ |
| FR-BIL-09 | Faktura PDF, hissə-hissə ödəniş planı (`installments`), hədiyyə kartı, promo kod, sığorta, vergi/e-qaimə | Cədvəl var, API yoxdur | ❌ |
| FR-BIL-10 | Valyuta: `number` (2 onluq) və ayrıca `currency`; çoxvalyutalılıq | Tək valyuta | ⚠️ |

### 6.5 Dashboard (FR-DSH)

| № | Tələb | Status |
|---|---|---|
| FR-DSH-01 | `GET /v1/dashboard/summary`: gün üzrə göstəricilər, gəlir qrafiki; `report:read` tələb edir | ✅ |
| FR-DSH-02 | Redis keşi (yoxdursa prosess-daxili keş); keş açarı tenant üzrə | ✅ |
| FR-DSH-03 | UI qrafikində etiketlər üst-üstə düşmür (seyrəldilir) | ✅ (testlə qorunur) |

### 6.6 Real vaxt (FR-RT)

| № | Tələb | Status |
|---|---|---|
| FR-RT-01 | SignalR hub `/hubs/notifications` (Gateway üzərindən); token `access_token` ilə | ✅ |
| FR-RT-02 | Bildiriş yalnız `event` + id-lər daşıyır (ad/məbləğ yox); qrup üzvlüyü **serverdə** token claim-lərindən hesablanır | ✅ |
| FR-RT-03 | Token bitəndə server bağlantını bağlayır | ✅ |

### 6.7 Offline sinxronizasiya, server tərəfi (FR-SYN)

| № | Tələb | Status |
|---|---|---|
| FR-SYN-01 | `GET /v1/sync/pull`, `GET /snapshot`, `POST /push`; eyni icazə və scope qaydaları, push audit olunur | ✅ |
| FR-SYN-02 | Konflikt həlli, `change_log`, cihaz vəziyyəti (`sync_state`, `sync_client_changes`) | ✅ |
| FR-SYN-03 | **Offline klient** (UI/mobil/desktop) | ❌ |

---

## 7. İnteqrasiya və hadisələr (INT)

| № | Tələb | Status |
|---|---|---|
| INT-01 | **Transactional outbox:** hadisə biznes dəyişikliyi ilə eyni DB tranzaksiyasında `outbox_messages`-ə yazılır; Workers RabbitMQ-yə göndərir, təkrar cəhd (`T009`) və metrikalar (`dentacore.outbox.*`) var | ✅ |
| INT-02 | **Inbox:** consumer-lər `inbox_messages` ilə təkrar emalı süzür | ✅ |
| INT-03 | Hadisə marşrut açarları: `patient.{registered,updated,deleted}`, `scheduling.{appointment-booked,cancelled,missed,rescheduled; patient-checked-in}`, `clinical.{visit-started,visit-closed,procedure-performed,note-signed,prescription-issued,treatment-plan-accepted,treatment-plan-completed}`, `billing.{invoice-issued,invoice-voided,payment-received,payment-refunded}`, `identity.{user-logged-in,user-locked-out,refresh-token-reuse-detected}` | ✅ |
| INT-04 | Consumer-lər: `NoShowConsumer`, `ProcedurePerformedConsumer`, `RealtimeConsumer` (SignalR), `AuditIndexConsumer`, `PatientIndexer(Service)` (ES indeksi, kursor `indexer_cursors`) | ✅ |
| INT-05 | Yük altında outbox boşalır (yazma ssenarisindən sonra 0 gözləyən) | ✅ (tək maşın ölçməsi) |
| INT-06 | Xarici inteqrasiyalar: SMS/e-poçt/WhatsApp, ödəniş şlüzləri, sığorta, e-qaimə/vergi, laboratoriya | ❌ |

---

## 8. Qeyri-funksional tələblər (NFR)

### 8.1 Təhlükəsizlik

| № | Tələb | Status |
|---|---|---|
| NFR-SEC-01 | Sirlər (JWT imza açarı, PII açarları, DB parolu) yalnız mühit dəyişəni/Secret-də; commit olunan konfiqurasiyada sirr yoxdur (Architecture testi və Trivy yoxlayır); imza açarını **yalnız Identity** görür | ✅ |
| NFR-SEC-02 | Brauzer: refresh token yalnız `HttpOnly; SameSite=Strict; Path=/api/session` cookie-də (ömür 7 gün), access token **yalnız yaddaşda** (storage-da token yoxdur: e2e), BFF route-ları **Origin yoxlayır** | ✅ |
| NFR-SEC-03 | Başlıqlar: `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`; **CSP yoxdur**, HSTS ingress-ə həvalədir | ⚠️ |
| NFR-SEC-04 | Asılılıq yoxlaması hər PR-da: `pnpm audit --prod`, NuGet zəiflik yoxlaması, Trivy (sirr + IaC), CodeQL (C#, JS/TS) | ✅ |
| NFR-SEC-05 | Kubernetes: non-root, `readOnlyRootFilesystem`, bütün capability atılıb, `seccomp: RuntimeDefault`, token mount yoxdur, default-deny `NetworkPolicy`; chart Secret yaratmır | ✅ (render və sxem yoxlanıb, klasterdə sınanmayıb) |
| NFR-SEC-06 | Penetrasiya testi, DAST, xarici audit; hüquqi uyğunluq (Azərbaycan qanunvericiliyi, GDPR, HIPAA) qiymətləndirməsi | ❌ |

Ətraflı: [security-and-privacy](guides/security-and-privacy.md) (boşluqlar §9).

### 8.2 Etibarlılıq və performans

| № | Tələb | Ölçülmüş nəticə | Status |
|---|---|---|---|
| NFR-PERF-01 | Yük testi (`tests/load/load.mjs`, Gateway üzərindən, 16 paralel, ssenari başına 8 s, **tək maşın**, ES və Redis yoxdur) | dashboard (keşli) 2017 rps, p95 16 ms; pasiyent siyahısı 232 rps, p95 79 ms; SQL axtarış 336 rps, p95 62 ms; qəbullar 306 rps, p95 75 ms; faktura siyahısı 162 rps, p95 99 ms (**p99 2290 ms, səbəb araşdırılmayıb**); pasiyent yaratma 212 rps, p95 110 ms; 0 xəta | ⚠️ |
| NFR-PERF-02 | Soak (saatlarla), 10⁶ pasiyentlik həcm, RabbitMQ geriləməsi, PG failover | Sınanmayıb | ❌ |
| NFR-REL-01 | Miqrasiya: versiyalı, yalnız irəli, hər fayl öz tranzaksiyasında, SHA-256 checksum ilə dəyişdirilmə qadağası, yarış zamanı uduzan geri qaytarılır | ✅ |
| NFR-REL-02 | ES əlçatmaz olanda axtarış SQL-ə düşür, əsas iş axını dayanmır | ✅ |
| NFR-REL-03 | Ehtiyat nüsxə: **age** ilə şifrəli logical nüsxə + SHA-256 manifest + bərpa təlimi (kiçik bazada saniyələr) | ✅ (məntiqi nüsxə) |
| NFR-REL-04 | PITR/WAL arxivi, RPO < 24 saat, **RTO ölçməsi** | Konfiqurasiya olunmayıb | ❌ |

### 8.3 Əlçatanlıq və UI keyfiyyəti

| № | Tələb | Status |
|---|---|---|
| NFR-A11Y-01 | **WCAG 2.2 AA** (axe, real kontrast) açıq və tünd mövzuda **bütün** ekranlarda (giriş, panel, pasiyentlər, yeni pasiyent, təqvim, maliyyə, istifadəçilər, rollar, hesab) | ✅ (Playwright) |
| NFR-A11Y-02 | Klaviatura ilə naviqasiya, "əsas məzmuna keç" keçidi, cədvəl başlıqları (`scope`), canlı status elementləri | ✅ |
| NFR-UI-01 | Dil: yalnız Azərbaycan; çoxdilli UI yoxdur | ⚠️ |
| NFR-UI-02 | Brauzer: yalnız Chromium sınanıb | ⚠️ |

### 8.4 Müşahidə (observability)

| № | Tələb | Status |
|---|---|---|
| NFR-OBS-01 | JSON log (`Logging__Format=json`); OTLP telemetriyası **opt-in** (`OTEL_EXPORTER_OTLP_ENDPOINT`); Gateway-də telemetriya yoxdur | ⚠️ |
| NFR-OBS-02 | Prometheus qaydaları (`promtool` ilə test olunub), Grafana paneli, OTel Collector konfiqurasiyası (validasiya olunub) | ✅ |
| NFR-OBS-03 | Metrikalar: `dentacore.outbox.*`, HTTP metrikaları; xəbərdarlıq: `/v1/auth/login` üzrə 401/429 artımı və s. | ✅ |

---

## 9. Veb interfeys (UI) tələbləri

### 9.1 Ekranlar

| Marşrut | Məzmun | İcazə (menyuda görünmə) | Status |
|---|---|---|---|
| `/login` | Giriş; hər iki sahə dolana qədər düymə qeyri-aktiv; ümumi səhv mesajı | — | ✅ |
| `/dashboard` | Göstəricilər, gəlir qrafiki | `report:read` | ✅ |
| `/patients`, `/patients/new`, `/patients/[id]` | Axtarış (ES→SQL), qeydiyyat (dublikat xəbərdarlığı), kart, allergiya, maskalı/açıq məlumat | `patient:read` | ✅ |
| `/calendar` | Gün görünüşü, qəbul statusu əməliyyatları (gəldi/gəlmədi/ləğv) | `appointment:read` | ✅ |
| `/billing`, `/billing/[id]` | Kassa smeni, faktura siyahısı və detalı, ödəniş (təkrar göndərmədən qorunma, artıq ödəniş bloku) | `invoice:read` | ✅ |
| `/users` | İstifadəçi cədvəli, yaratma (rol, filial), rollar, parol, söndür/aç | `user:manage` | ✅ |
| `/roles` | Rolun icazələri, scope, refund limiti; qorunan rollar read-only | `user:manage` | ✅ |
| `/account` | Öz parolunu dəyişmə (adın üzərindən) | hər istifadəçi | ✅ |

Təsdiq: [user-guide](guides/user-guide.md) (13 real skrinşot); naviqasiya rola görə dəyişir (e2e: həkim və resepşn ilk əlçatan bölməyə düşür).

### 9.2 UI qaydaları

| № | Tələb | Status |
|---|---|---|
| FR-UI-01 | Tipli API klienti OpenAPI-dən; 401-də bir dəfə token yenilənir, alınmazsa çıxış | ✅ |
| FR-UI-02 | Server mətni (PHI ola bilər) istifadəçiyə göstərilmir: yalnız sabit `code`-a görə xəritələnmiş Azərbaycan mesajı | ✅ |
| FR-UI-03 | Tema: açıq/tünd, istifadəçi seçimi yadda qalır | ✅ |
| FR-UI-04 | Mobil/planşet uyğunlaşması, offline rejim, çap şablonları | ❌ (responsive dizayn yoxlanmayıb) |

---

## 10. Məlumat modeli (xülasə)

Tam sxem: [02-database-design](02-database-design.md). Miqrasiyalar: `db/migrations/platform/P001`, `db/migrations/tenant/T001–T012`.

| Qrup | Cədvəllər | API/UI örtüyü |
|---|---|---|
| Platforma | `platform.plans`, `tenants`, `tenant_domains`, `licenses`, `login_directory` | Tenant həlli; idarəetmə UI/API yoxdur |
| Ümumi | `change_log`, `outbox_messages`, `inbox_messages`, `audit_log` | Daxili |
| Kimlik/təşkilat | `branches`, `rooms`, `users`, `permissions`, `roles`, `role_permissions`, `user_roles`, `user_devices`, `refresh_tokens` | İstifadəçi/rol/filial: ✅; otaq/cihaz: ❌ |
| Pasiyent | `patients`, `patient_allergies`, `patient_conditions`, `patient_medications`, `anamnesis`, `patient_family_links`, `insurance_companies`, `patient_insurance_policies`, `consent_templates`, `patient_consents`, `patient_documents` | Pasiyent, allergiya, tibbi profil: ✅; qalanı cədvəl səviyyəsində |
| Qəbul | `provider_schedules`, `time_off`, `appointment_recurrences`, `appointments`, `appointment_reminders`, `waitlist_entries`, `queue_tickets` | Qəbul, növbə, gözləmə, slotlar: ✅ |
| Klinik | `visits`, `tooth_records`, `perio_charts`, `procedure_codes`, `treatment_plans`, `treatment_plan_items`, `prescriptions`, `clinical_notes` | Perio-çartdan başqa: ✅ |
| Maliyyə | `services`, `invoices`, `invoice_items`, `cash_shifts`, `payments`, `installment_plans`, `installments`, `gift_cards`, `promo_codes` | Qiymət, faktura, ödəniş, refund, smen: ✅; qalanı ❌ |
| Sinxronizasiya/indeks | `sync_state`, `sync_client_changes`, `indexer_cursors` | Server: ✅ |

**Tələblər:** DB trigger-ləri `row_version`-u artırır; `audit_log` və `payments` dəyişməzdir; `users` sinxronizasiyaya düşmür; pul `numeric`; vaxtlar `timestamptz`. Əlavə sütunlar/cədvəllər **additiv** miqrasiya ilə, mövcud fayl dəyişdirilmədən əlavə olunur.

---

## 11. Deploy və istismar (OPS)

| № | Tələb | Status |
|---|---|---|
| OPS-01 | Hər host üçün Dockerfile (non-root); `docker-compose` ilə lokal/tək-server; konfiqurasiya mühit dəyişənləri ilə ([09-deployment §4](09-deployment.md)) | ⚠️ (Dockerfile-lar `hadolint` ilə yoxlanıb, **imiclər qurulmayıb** — bu mühitdə Docker yoxdur) |
| OPS-02 | Helm chart (`infra/helm/dentacore`): Deployment-lar, Service, Ingress, ConfigMap, migrasiya Job-u, ehtiyat nüsxə CronJob-u, NetworkPolicy; 36/36 `kubeconform`, sirr yoxdur, imza açarı yalnız identity-api | ⚠️ (render/sxem; **real klasterdə sınanmayıb**) |
| OPS-03 | `db/migrate.sh`: `up`, `create-tenant`, `status`, `baseline`; `db/test-migrate.sh` testi | ✅ |
| OPS-04 | Dev yığını skripti (`infra/dev/run-stack.sh`): 6 servis + gateway + miqrasiya + seed (DevSeed) | ✅ |
| OPS-05 | CI (`ci.yml`): 9 yoxlama — API kontraktı (lint, tiplər, sənəd keçidləri), Backend (unit+inteqrasiya real servislərlə), Frontend (tip, lint, unit, build), E2E (Playwright real stack + API bələdçisi nümunələri), Təhlükəsizlik, Miqrasiya/Helm/Prometheus; `codeql.yml` (3 analiz) | ✅ (real GitHub runner-də yaşıl) |
| OPS-06 | `release.yml` (imic build, imzalama, push) | ⚠️ (yazılıb, **heç vaxt işləməyib**) |
| OPS-07 | Runbook-lar: miqrasiya, bərpa təlimi, açar itkisi, ES yenidən indeksləmə ([09-deployment §9](09-deployment.md)) | ✅ (sənəd) |
| OPS-08 | Lokal server üçün quraşdırma paketi/quraşdırıcı, yeniləmə mexanizmi, lisenziyalama | ❌ |

---

## 12. Qəbul meyarları və test sübutu

### 12.1 Test piramidası (son tam ölçmə)

| Səviyyə | Alət | Say | Nəticə |
|---|---|---|---|
| Arxitektura | xUnit | 9 | keçdi |
| Backend unit | xUnit | 414 | keçdi |
| Backend inteqrasiya (real PG/RabbitMQ/Redis) | xUnit + WebApplicationFactory | 281 | 253 keçdi, **28 atlandı** (Elasticsearch tələb edir; CI-də ES ilə işləyir) |
| **Backend cəmi** | | **704** | 676 keçdi, 28 atlandı, 0 uğursuz |
| Frontend unit/komponent | Vitest + Testing Library | 105 (api-client 13, ui 12, web 80) | keçdi, coverage hədləri keçdi |
| E2E | Playwright (Chromium) + real backend | 16 | keçdi (o cümlədən WCAG axe) |
| API bələdçisi nümunələri | `tests/docs/api-guide-examples.sh`, canlı stack | 88 yoxlama | keçdi; təmiz bazada da (yoxlanılıb) |
| Sənəd yoxlayıcısı | `tests/docs/check-docs.py` | keçidlər, anchor-lar, şəkillər, skript yolları, ADR indeksi, bələdçidəki hər `curl`-in skriptdə olması | keçdi |
| Yük | `tests/load/load.mjs` | 7 ssenari | bölmə 8.2 |

### 12.2 Testin keyfiyyət qaydaları

1. **Mock yalnız sərhəddə:** DB, broker, keş real servislərlə sınanır.
2. **Dişli test:** kritik testlər kodu qəsdən pozub (mutasiya) yoxlanılıb: bu iş üçün 7 backend və 5 frontend mutasiyası edildi, hər birində müvafiq test düşdü.
3. **Atlanmış ≠ keçmiş:** CI atlanmış testi qəbul etmir (`tests/ci/assert-no-skips.py`).
4. **Default-deny** və **təhlükəsiz log** qaydaları avtomatik testlə qorunur.
5. `TreatWarningsAsErrors` + analizatorlar testlərə də şamildir.

### 12.3 Qəbul ssenariləri (mərkəzi)

| № | Ssenari | Sübut |
|---|---|---|
| ACC-01 | İdarəçi giriş edir, yeni istifadəçi və rol təyin edir; işçi öz rolunun icazələri ilə girir; idarəçi onu söndürür, işçi girə bilmir | e2e `admin.spec.ts` |
| ACC-02 | Resepşn pasiyent qeyd edir (dublikat xəbərdarlığı ilə), məlumat maskalıdır; həkim/resepşn rola görə fərqli menyu görür | e2e `patients`, `auth` |
| ACC-03 | Qəbul təqvimdə görünür, "gəldi" statusu dəyişir; eyni slota 10 paralel sorğudan 1-i uğurlu | e2e `calendar`, inteqrasiya |
| ACC-04 | Kassir smen açır, faktura üzrə nağd (hissə) və kartla (qalıq) ödəniş qəbul edir; artıq ödəniş serverə çatmır | e2e `billing` |
| ACC-05 | Ödənişi eyni `Idempotency-Key` ilə təkrar göndərmək ikinci ödəniş yaratmır | API bələdçisi nümunəsi |
| ACC-06 | İstifadəçi parolunu dəyişir: yanlış cari parol rədd olunur, uğurdan sonra bütün sessiyalar bağlanır, köhnə parol işləmir | e2e + inteqrasiya |
| ACC-07 | ES söndürülü olsa pasiyent axtarışı SQL ilə işləyir | e2e |
| ACC-08 | Bütün ekranlar WCAG 2.2 AA-dan keçir (açıq və tünd) | e2e axe |
| ACC-09 | Başqa tenant-ın tokeni və ya başqa filialın qeydi əlçatmazdır | inteqrasiya (tenant guard, scope) |
| ACC-10 | CI-nin 9 yoxlamasının hamısı yaşıldır | PR #1 |

### 12.4 Açıq müşahidələr (dürüstlük qeydi)

- **Scheduling testi flake:** `Ten_simultaneous_bookings_of_the_same_slot_produce_exactly_one_appointment` CI-də bir dəfə düşdü (`Expected: 9, Actual: 0`: 1 uğurlu, qalan 9-un statusu `409` olmadı), lokalda 12/12 keçdi, təkrar işlətmədə CI keçdi. **Kök səbəb müəyyən edilməyib**; testdə status paylanmasını göstərən mesaj əlavə olunmalıdır (təklif).
- `GET invoices` p99 = 2290 ms (bölmə 8.2): səbəb araşdırılmayıb.

---

## 13. Sənədləşdirmə tələbləri

| Sənəd | Auditoriya | Doğrulama |
|---|---|---|
| [README](../README.md), [docs/README](README.md) | Hamı | `check-docs.py` |
| [STATUS](STATUS.md) | Qərar verənlər | Hər iddia testə/əmrə bağlıdır |
| [user-guide](guides/user-guide.md) | Klinika işçiləri | Real UI-dan skrinşotlar |
| [api-guide](guides/api-guide.md) | İnteqratorlar | Hər `curl` canlı stack-də işləyir |
| [developer-guide](guides/developer-guide.md) | Developer | Əmrlər işlədilib |
| [security-and-privacy](guides/security-and-privacy.md) | Təhlükəsizlik/hüquq | Koda qarşı yoxlanıb |
| [adr/](adr/README.md) | Developer | Real koda görə |

Tələb: hər API və ya UI dəyişikliyi eyni PR-da kontrakt, bələdçi və testi yeniləyir; `check-docs.py` və nümunə skripti CI-dədir.

---

## 14. Qurulmayanlar (həcmdən kənar) və boşluqlar

**Modullar:** Flutter mobil, .NET MAUI desktop, AI modulları, laboratoriya, radiologiya, HR/əmək haqqı, mühasibatlıq, CRM/marketinq, anbar/inventar, sığorta, e-qaimə/vergi, ödəniş şlüzləri, SMS/e-poçt/WhatsApp, çoxdilli UI, offline klient UI-ı.

**Qurulmuş modullardakı boşluqlar** (ciddiliyə görə):

1. Klinik məzmun şifrələnmir; açar rotasiyası yoxdur (FR-PRIV-07/08).
2. 2FA təsdiqi, "parolu unutdum", dəvət e-poçtu yoxdur (FR-AUTH-10/11).
3. 5 rolun icazəsi susmaya görə boşdur; hazır şablon yoxdur (bölmə 3.3).
4. Tək DB rolu bütün tenant-lar üçün (FR-TEN-05).
5. Veb-də CSP yoxdur (NFR-SEC-03).
6. Pasiyent anonimləşdirmə/ixrac, razılıq iş axını, saxlama müddəti siyasəti yoxdur.
7. Real mühitdə sınaq yoxdur: imiclər qurulmayıb, `release.yml` işləməyib, Helm klasterdə qurulmayıb, PITR və RTO ölçülməyib (OPS-01/02/06, NFR-REL-04).
8. Yük testi qısa və tək maşındadır; soak və böyük həcm sınanmayıb (NFR-PERF-02).
9. Penetrasiya testi, DAST və hüquqi qiymətləndirmə aparılmayıb (NFR-SEC-06).
10. Xəta cavabında `traceId`/`errors`, `RateLimit-*` başlıqları, Gateway telemetriyası yoxdur.

---

## 15. Təklif olunan növbəti mərhələlər (prioritet sırası ilə)

| № | İş | Asılılıq/qərar |
|---|---|---|
| 1 | Dəvət və "parolu unutdum" e-poçtu | E-poçt göndərmə provayderi seçimi (SMTP və ya xarici) |
| 2 | Hazır rol şablonları (menecer, gigiyenist, maliyyə və s.) | Klinikanın təsdiqi |
| 3 | Real mühitdə sınaq: imic build, `release.yml`, staging, bərpa təlimi, RTO ölçməsi | Docker/Kubernetes mühiti |
| 4 | 2FA təsdiqi, açar rotasiyası, CSP | — |
| 5 | Klinik məzmun şifrələməsi, anonimləşdirmə axını | Hüquqi tələblərin dəqiqləşməsi |
| 6 | Xatırlatmaların göndərilməsi (SMS/e-poçt) | Provayder seçimi |
| 7 | Növbəti modullar: laboratoriya, anbar, mühasibatlıq | Prioritet və tələblər sifarişçidən |
| 8 | Scheduling flake-nın kök səbəbi; faktura p99 araşdırması | — |

## 16. İzlənilənlik (traceability)

Hər tələb nömrəsi **bu sənəddə**, test sübutu `backend/tests`, `frontend/apps/web/test|e2e`, `tests/docs` altındadır; kontrakt: `api/openapi.yaml`; real vəziyyət: [STATUS](STATUS.md). Tələb dəyişəndə bu TZ-nin versiyası artırılır və [CHANGELOG](../CHANGELOG.md)-a yazılır.
