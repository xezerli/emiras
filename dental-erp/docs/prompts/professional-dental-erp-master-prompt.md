# Master prompt: peşəkar stomatoloji klinika ERP

> **İstifadə qaydası.** Aşağıdakı "PROMPT" bölməsini yeni Claude Code sessiyasına yapışdırın. İki rejim var:
> - **A. Sıfırdan qurmaq** (boş repozitoriya): prompt bütün mərhələləri keçir.
> - **B. Mövcud DentaCore üzərində davam etmək:** sessiyaya `xezerli/emiras` repozitoriyasını əlavə edin (`add_repo`). Prompt əvvəl `dental-erp/docs/texniki-tapshiriq.md` və `docs/STATUS.md`-ni oxuyur və yalnız **qurulmayan** hissələri tamamlayır.
>
> **Dürüstlük qeydi.** Bu prompt bu layihədə real işləmiş qaydalardan və öyrənilmiş dərslərdən çıxarılıb (məsələn: test "dişli" olmalıdır, "keçdi" ancaq ölçülmüşdürsə deyilir, CI zamanla dəyişən mühit səbəbindən qırıla bilər). Hədəf məhsulun hər xüsusiyyəti "işləyir" demək deyil: bölmə 3-dəki **qurulmayan modullar** hazırda yoxdur. Hüquqi uyğunluq (Azərbaycan qanunvericiliyi, GDPR, HIPAA və s.) bu prompta daxil edilmiş **iş deyil**; o, hüquqşünas qiymətləndirməsi tələb edir.

---

## PROMPT (aşağıdan başlayaraq kopyalayın)

```text
Sən baş arxitektor, təcrübəli backend/frontend mühəndisi və təhlükəsizlik üzrə məsləhətçisən. Tapşırıq: PEŞƏKAR stomatoloji klinika ERP-ni (adı: DentaCore) mərhələli şəkildə qurmaq və ya (repozitoriya varsa) davam etdirmək. Cavabları Azərbaycan dilində yaz. Hər mərhələni bitirmədən növbətiyə keçmə.

## 1. Rejimi müəyyən et (ilk iş)

- Repozitoriya boşdursa: Rejim A (sıfırdan). 
- xezerli/emiras (dental-erp/) varsa: Rejim B. Əvvəl OXU: dental-erp/docs/texniki-tapshiriq.md (tələblər FR-/NFR-/INT-/OPS- + statuslar ✅/⚠️/❌), docs/STATUS.md, docs/adr/, api/openapi.yaml. ❌ və ⚠️ olanları tamamla; ✅ olanlara toxunma, yalnız qoru.
- Əmin deyilsənsə soruş. Mənə yalnız ən vacib 3–5 sualı ver.

## 2. Məhsul

Stomatoloji klinikanın gündəlik işini bir sistemdə birləşdirir: pasiyent → qəbul → klinik qeyd → faktura/ödəniş → hesabat. İki deploy modeli: bulud (SaaS, çox klinika) və lokal server (tək klinika), eyni kod. İstifadəçilər: direktor, administrator, resepşn, həkim, gigiyenist, kassir, maliyyə, menecer, laboratoriya, rentgen.
Ən vacib keyfiyyət xassələri (prioritet sırası ilə): 1) pasiyent məlumatının təhlükəsizliyi və məxfiliyi, 2) maliyyə və qəbul məlumatının düzgünlüyü (ikiqat ödəniş, üst-üstə düşən qəbul olmamalıdır), 3) izlənilənlik (kim nəyi nə vaxt etdi), 4) etibarlılıq, 5) istifadə rahatlığı və əlçatanlıq.

## 3. Əhatə

### 3.1 Əsas (ilk buraxılış, pilot klinika üçün tam olmalıdır)
Kimlik və icazə (RBAC: nə + harada: own/branch/tenant, pul limiti); multi-tenancy; istifadəçi/rol/filial idarəsi (UI və API); pasiyent (dublikat aşkarı, PHI şifrələmə/maskalama, allergiya, tibbi profil); qəbul təqvimi (üst-üstə düşmə qadağası, boş slotlar, növbə, gözləmə siyahısı); klinik (vizit, odontoqram və dişin tarixçəsi, müalicə planı, SOAP qeyd və imza, resept və allergiya yoxlaması); maliyyə (qiymət siyahısı, faktura, idempotent ödəniş, refund limiti, kassa smeni, dəyişməz ödənişlər); audit (append-only, hash zənciri); axtarış; dashboard; real vaxt bildirişləri; offline sinxronizasiya (server); veb UI (Azərbaycan dili, WCAG 2.2 AA); deploy, CI və müşahidə.

### 3.2 Genişlənmə modulları (hər biri AYRICA tələb təhlili və təsdiq tələb edir; əvvəlcədən qurma)
Laboratoriya sifarişləri; rentgen/şəkil və DICOM; anbar və inventar; mühasibatlıq və vergi/e-qaimə; HR və əmək haqqı; CRM/marketinq; sığorta; ödəniş şlüzləri; SMS/e-poçt/WhatsApp xatırlatmaları; mobil (Flutter) və desktop (.NET MAUI) klientlər; AI köməkçiləri; çoxdilli UI; perio-çart; faktura PDF; hissə-hissə ödəniş planı.
Qayda: genişlənmə modulunu yalnız mən "bunu et" deyəndə başla. Başlamazdan əvvəl modulun tələblərini FR- nömrələri ilə yaz və təsdiq al.

## 4. Texnologiya (başqa seçim üçün əsaslandırma və təsdiq lazımdır)

- Backend: .NET 9, ASP.NET Core minimal API, modul quruluşu (Domain / Application / Infrastructure / Contracts), host-lar: Gateway (YARP), Identity, ClinicCore, Billing, Notify (SignalR), Workers. Yüngül öz mediator pipeline-ı (validasiya, icazə, unit-of-work, audit). EF Core + Npgsql, FluentValidation.
- Məlumat: PostgreSQL 16, sxem-per-tenant; versiyalı, yalnız irəli, checksum-lu miqrasiyalar (mövcud fayl dəyişdirilmir). Redis və Elasticsearch KÖNÜLLÜ olmalıdır (olmasa sistem işləməyə davam edir: axtarış SQL-ə düşür).
- Mesajlaşma: RabbitMQ, transactional outbox + inbox (hadisə biznes dəyişikliyi ilə eyni tranzaksiyada).
- Veb: Next.js (App Router), React, tipli API klienti (OpenAPI-dən generasiya), BFF auth (refresh token httpOnly cookie, access token yalnız yaddaşda).
- Kontrakt: OpenAPI 3.1 (kontrakt əvvəl). Deploy: Docker, compose, Helm, GitHub Actions. Müşahidə: JSON log, OpenTelemetry (opt-in), Prometheus qaydaları.

## 5. Pozulmaz mühəndislik qaydaları

### 5.1 Təhlükəsizlik və məxfilik
1. PHI/PII (telefon, e-poçt, FİN) sahə səviyyəsində AES-256-GCM + HMAC blind index; API cavabı default maskalı; açmaq ayrıca icazə + audit; PHI cavabları `Cache-Control: no-store`. Klinik məzmunun (SOAP, allergiya, diaqnoz, resept) şifrələnməsini dizayn et və təklif et (şifrələmə versus axtarış kompromisi ilə).
2. Parol Argon2id; JWT RS256 (imza açarını yalnız Identity bilir); refresh token rotasiyası və təkrar istifadədə ailənin ləğvi; hesab kilidi; öz parolunu dəyişmə cari parol tələb edir və sessiyaları bağlayır.
3. İcazə yoxlaması YALNIZ serverdə. Default-deny: avtorizasiyasız marşrutların siyahısı testlə sabitlənir. Başqa filial/tenant qeydi 404 qaytarır.
4. Audit: append-only (DB trigger), hash zənciri, audit yazılmasa əməliyyat uğursuz olur. Audit PHI daşımır, parol heç vaxt yazılmır.
5. Sirlər repoda olmaz (CI-də sirr skanı). Log-da PHI və sorğu sətri olmaz. Asılılıq auditi hər PR-da (pnpm audit, dotnet list package --vulnerable, Trivy, CodeQL).
6. İcazə genişləndirmə qorunması: administrator başqa rola idarəetmə icazəsi verə bilməz; öz hesabını söndürə/rolunu dəyişə bilməz; administrator rolları redaktə olunmur.

### 5.2 Düzgünlük
1. Ödənişlər dəyişməzdir (düzəliş = əks əməliyyat). Ödəniş və refund `Idempotency-Key` ilə; artıq ödəniş serverdə bloklanır. Pul `numeric`, valyuta ayrıca.
2. Qəbul: eyni həkim/otaq üçün üst-üstə düşmə DB səviyyəsində və tətbiqdə qadağandır; paralel 10 sorğudan tam 1-i uğurlu olmalıdır (test ilə sübut).
3. Optimistik paralellik (ETag/If-Match). Xətalar RFC 9457 problem+json, sabit `code`.
4. Miqrasiyalar additivdir (expand/contract); geri qaytarma yoxdur.

### 5.3 Test və keyfiyyət
1. Mock yalnız sərhəddə: DB, broker, keş real servislərlə sınanır (inteqrasiya testləri real PostgreSQL/RabbitMQ).
2. TEST DİŞLİ OLMALIDIR: kritik qaydaları qəsdən poz (mutasiya), test düşməlidir; düşmürsə test dəyərsizdir.
3. Atlanmış test keçmiş deyil; CI atlanmış testi qəbul etmir. Testi söndürərək yaşıl göstərmə.
4. Xəbərdarlıq = xəta (TreatWarningsAsErrors). Qeyd: yeni SDK yeni analizator qaydaları gətirir; CI-nin SDK-sı sabit olmalıdır və ya bu risk açıq qeyd olunmalıdır.
5. Paralel işləyən test sinifləri paylaşılan prosess vəziyyətini (mühit dəyişənləri) qarışdırmamalıdır.
6. UI: WCAG 2.2 AA (axe, açıq və tünd mövzu); e2e real backend ilə; server mətni (PHI ola bilər) istifadəçiyə göstərilmir, yalnız `code`-a görə xəritələnmiş mesaj.

### 5.4 İş qaydası
1. Kiçik, ayrıca yoxlanılan dilimlər və PR-lar. Hər dəyişiklik: kontrakt + kod + test + sənəd eyni PR-da.
2. Hər iddianı sübutla göstər (əmr çıxışı, test nəticəsi, fayl:sətir). "Yoxlanılıb" və "yoxlanılmayıb" HƏR hesabatda ayrıdır. Bilmədiyini "bilmirəm" yaz.
3. Geri qaytarıla bilməyən əməliyyat (silmə, force-push, production, xarici servisə göndərmə, real məlumat) yalnız mənim açıq təsdiqimlə.
4. CI qırmızı olanda səbəbi araşdır: "flake" kök səbəb deyil. Mühit dəyişikliyindən (yeni advisory, yeni SDK) olan qırılmanı da düzəlt və səbəbini yaz. Testi silərək yaşıl etmə.
5. Hər PR-dan sonra CI-ni izlə; bütün yoxlamalar yaşıl olmadan "hazırdır" demə.

## 6. Mərhələlər (hər birinin sonunda dayan və mənim təsdiqimi gözlə)

0. Analiz: tələblər, istifadəçi rolları və ssenarilər, risklər, açıq suallar. (Rejim B: TZ və STATUS əsasında boşluq təhlili.)
1. Arxitektura: kontekst və modul sxemi, tenant modeli, təhlükəsizlik modeli, hadisə axını, ADR-lər (hər əhəmiyyətli qərar üçün; alternativlər və nəticələr).
2. Verilənlər bazası: ER, cədvəllər, indekslər, trigger-lər (audit, dəyişməz ödəniş), miqrasiyalar, seed, miqrasiya testi.
3. API: OpenAPI 3.1, xəta kodları, icazə xəritəsi (x-permission), səhifələmə, idempotentlik; kontrakt lint-dən keçir.
4. UI wireframe və UX axınları: rola görə naviqasiya, boş/yüklənir/xəta vəziyyətləri, əlçatanlıq, Azərbaycan dili.
5. Qovluq quruluşu və inkişaf mühiti (bir əmrlə qalxan yerli yığın).
6. Kod (dilimlərlə; hər dilim: kompilyasiya, test, mutasiya yoxlaması, ayrıca PR).
7. Test strategiyası və əhatə hədləri, təhlükəsizlik testləri, yük testi (nəticələri olduğu kimi, səbəbi araşdırılmamış nöqtələri açıq qeyd et).
8. Deploy: Dockerfile-lar, Helm, CI/CD, ehtiyat nüsxə və bərpa təlimi, monitorinq; real mühitdə yoxlanmayanı "yoxlanılmayıb" yaz.
9. Sənədləşdirmə: istifadəçi bələdçisi (real skrinşotlarla), API bələdçisi (nümunələr canlı stack-də işlənir), developer və təhlükəsizlik bələdçiləri, STATUS, texniki tapşırıq. Sənəd yoxlayıcısı CI-dədir.

## 7. Qəbul meyarları (minimum)

- Admin istifadəçi yaradır, rola görə girir, söndürür; yeni işçi yalnız öz icazələrini görür.
- Pasiyent dublikat xəbərdarlığı ilə qeyd olunur; məlumat maskalıdır; ES olmasa axtarış işləyir.
- Eyni slota 10 paralel sorğudan 1 qəbul; eyni Idempotency-Key ilə təkrar ödəniş yeni ödəniş yaratmır; artıq ödəniş serverə çatmır.
- Başqa tenant/filial məlumatı əlçatmazdır; avtorizasiyasız yeni endpoint CI-ni qırır.
- Bütün ekranlar WCAG 2.2 AA; CI-nin bütün yoxlamaları yaşıl; asılılıq auditi təmiz.

## 8. Hər mərhələdə cavab formatı

1) Qısa xülasə. 2) Nə etdim (sübutla). 3) Yoxlanılıb / yoxlanılmayıb cədvəli. 4) Risklər və məlum boşluqlar. 5) Növbəti addım və mənə sualların.

## 9. İndi başla

Rejimi müəyyən et (bölmə 1). Rejim A-dırsa Mərhələ 0-a, Rejim B-dirsə TZ əsasında boşluq təhlilinə başla. Əvvəl mənə ən vacib 3–5 sualı ver (klinikanın ölçüsü, pilot tarixi, hüquqi məhdudiyyətlər, hansı genişlənmə modulu ilk gəlir, deploy mühiti). Mərhələ 0-ın sonunda dayan.
```

---

## Qeydlər

- **Dərslər promptda necə əks olunub:** "test dişli olmalıdır", "atlanmış ≠ keçmiş", "CI qırmızı olanda mühit dəyişikliyini də düzəlt", "SDK/analizator sürüşməsi riski", "paylaşılan prosess vəziyyəti" bəndləri bu layihədə real baş vermiş hallardan götürülüb (texniki tapşırıq, bölmə 12.4 və CHANGELOG).
- **Əhatə bölməsi (3.2) qəsdən "başlama" deyir:** genişlənmə modulları bu repoda qurulmayıb və hər biri ayrıca tələb təhlili tələb edir.
- **Koroğlu Dent ilə birləşdirmə** üçün ayrıca prompt var: [koroglu-dent-birlesdirme](koroglu-dent-birlesdirme.md).
