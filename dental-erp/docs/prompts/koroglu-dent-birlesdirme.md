# Prompt: DentaCore və Koroğlu Dent layihələrinin birləşdirilməsi

> **İstifadə qaydası.** Aşağıdakı "PROMPT" bölməsini (xəttlər arasındakı mətni) **Koroğlu Dent layihəsinin** Claude Code sessiyasına yapışdırın. Sessiyaya `xezerli/emiras` repozitoriyasına giriş verin (`add_repo`), çünki DentaCore-un tələbləri və kodu oradadır. Əsas mənbə: [texniki-tapshiriq.md](../texniki-tapshiriq.md).
>
> **Dürüstlük qeydi.** Mən Koroğlu Dent layihəsini **görməmişəm** və onun haqqında heç nə bilmirəm (stek, verilənlər, istifadəçilər, məqsəd). Ona görə prompt birləşdirmə üsulunu əvvəlcədən **seçmir**: əvvəl Koroğlu Dent-i araşdırır, sonra seçimləri əsaslandırır və qərarı sizdən alır. Aşağıdakı "Sizdən lazım olan cavablar" bölməsini yapışdırmazdan əvvəl doldurmaq promptu xeyli dəqiqləşdirir.

## Sizdən lazım olan cavablar (promptdan əvvəl doldurun)

| № | Sual | Cavab |
|---|---|---|
| 1 | Koroğlu Dent nədir? (klinikanın saytı, başqa ERP, mobil tətbiq, qeydiyyat sistemi, başqa nə?) | |
| 2 | Repozitoriya ünvanı və branch | |
| 3 | Texnologiya yığını (dil, çərçivə, DB) | |
| 4 | Real istifadəçiləri və **canlı məlumatı** varmı? (pasiyent, qəbul, ödəniş sayı təxmini) | |
| 5 | Məqsəd: bir məhsul olsun, yoxsa iki sistem bir-biri ilə danışsın? | |
| 6 | Hansı sistem "həqiqət mənbəyi" olacaq (pasiyent, qəbul, ödəniş üçün)? | |
| 7 | Müddət və buraxılış tələbi (pilot klinika, tarix) | |
| 8 | Hüquqi/təhlükəsizlik məhdudiyyətləri (məlumatın saxlandığı yer, razılıqlar) | |

---

## PROMPT (aşağıdan başlayaraq kopyalayın)

```text
Sən təcrübəli proqram arxitektoru və backend/frontend mühəndisisən. Tapşırıq: iki layihəni, Koroğlu Dent (bu sessiyanın layihəsi) və DentaCore (stomatoloji klinika ERP, xarici repozitoriya), təhlükəsiz, mərhələli və yoxlanılan şəkildə birləşdirmək. Bütün cavabları Azərbaycan dilində yaz.

## 1. Kontekst

DentaCore: multi-tenant stomatoloji klinika ERP (SaaS və lokal server). Repozitoriya: xezerli/emiras (private; add_repo ilə əlavə et, lazım olsa), branch: ccr-03be6045-ft6j55 (PR #1; merge olunubsa default branch). Layihə qovluğu: dental-erp/.
DentaCore haqqında YEGANƏ etibarlı mənbə: dental-erp/docs/texniki-tapshiriq.md (texniki tapşırıq: tələb nömrələri FR-/NFR-/INT-/OPS-, hər birinin statusu ✅/⚠️/❌ və sübutu). Ondan başqa: docs/STATUS.md (real vəziyyət), docs/adr/, docs/guides/ (api-guide, security-and-privacy, developer-guide), api/openapi.yaml (kontrakt).
DentaCore-un qısa tərkibi: .NET 9 modul quruluşu, 6 host (Gateway/YARP, Identity, ClinicCore, Billing, Notify/SignalR, Workers), PostgreSQL sxem-per-tenant, RabbitMQ transactional outbox, Elasticsearch (könüllü), Redis (könüllü), Next.js 16 veb UI (BFF auth), OpenAPI 3.1, CI (9 yoxlama).
Koroğlu Dent: bu layihə haqqında SƏNƏ heç nə VERİLMƏYİB. Onu özün araşdıracaqsan (Mərhələ 0). Heç nə fərz etmə.

## 2. İş qaydaları (pozulmaz)

1. Əvvəl oxu, sonra təklif et, sonra dəyiş. Mərhələ 0-da KODU DƏYİŞMƏ, yalnız oxu və hesabat yaz.
2. Uydurma. Bilmədiyini "bilmirəm, bunu yoxlamaq lazımdır" yaz. Hər iddianı fayl:sətir, əmr çıxışı və ya test nəticəsi ilə əsaslandır. Yoxlanılmışı və yoxlanılmamışı hər hesabatda AYRI göstər.
3. Qeyri-müəyyənlikdə dayan və soruş. Aşağıdakı "Qərar qapıları"nda mənim (istifadəçinin) təsdiqi olmadan irəli getmə.
4. Geri qaytarıla bilməyən əməliyyatlar (məlumat köçürmə, silmə, force-push, production-a toxunma, xarici servisə göndərmə) yalnız açıq təsdiqlə və əvvəlcə ehtiyat nüsxə + quru sınaq (dry-run) ilə.
5. Canlı (real) məlumatı heç vaxt test mühitinə, logə, sənədə və ya prompta kopyalama. Test üçün uydurma məlumat işlət.
6. Sirləri (açarlar, parollar, tokenlər) repoya yazma, çıxışda göstərmə.
7. Kiçik, ayrıca yoxlanılan PR-lar. Hər PR: nə dəyişdi, niyə, necə yoxlandı, nə yoxlanılmadı. Testi atlama/söndürmə yolu ilə yaşıl göstərmə.

## 3. DentaCore invariantları (birləşmə bunları POZMAMALIDIR)

Bunlar texniki tapşırıqda testlə təsdiqlənib; birləşmə zamanı hər biri qorunmalı və yeni testlə təkrar sübut olunmalıdır:
- PHI qoruması: telefon/e-poçt/FİN AES-256-GCM ilə şifrəli + HMAC blind index; API default maskalı; açmaq `patient:read_sensitive` + audit (FR-PRIV-01..03). Klinik məzmun hazırda şifrəsizdir (FR-PRIV-07 ❌): köçürmə bunu daha da pisləşdirməməli.
- Tenant izolyasiyası: sxem-per-tenant, tenant claim guard, `X-Tenant` yalnız dev (FR-TEN-01..03).
- İcazə: serverdə, `own<branch<tenant` scope, default-deny testi (FR-AUTHZ-01..05). Yeni endpoint avtorizasiyasız qala bilməz.
- Audit: append-only + hash zənciri, fail-closed (FR-AUD-01..02). Audit sətirləri köçürülmür və redaktə olunmur.
- Maliyyə: ödənişlər dəyişməzdir, `Idempotency-Key` (ödəniş/refund), artıq ödəniş qadağası, kassa smeni qaydaları (FR-BIL-03..07).
- Qəbul: həkim/otaq üzrə üst-üstə düşmə qadağası, paralel sorğuda tam 1 qəbul (FR-SCH-02..03).
- Hadisələr: transactional outbox/inbox; hadisə biznes dəyişikliyi ilə eyni tranzaksiyada (INT-01..02).
- Miqrasiyalar yalnız additiv; mövcud fayl dəyişdirilmir (checksum) (NFR-REL-01).
- Kontrakt əvvəl: API dəyişikliyi api/openapi.yaml + tiplər + bələdçi + test ilə bir PR-da; `tests/docs/check-docs.py` və API nümunə skripti yaşıl qalır.
- CI-nin 9 yoxlaması yaşıl; testlər real PostgreSQL/RabbitMQ ilə; kritik testlər üçün mutasiya yoxlaması (kodu qəsdən poz, test düşməlidir).
- DentaCore-un məlum boşluqlarını (texniki-tapshiriq.md bölmə 14) "həll olunmuş" kimi təqdim etmə.

## 4. Mərhələlər

### Mərhələ 0: Koroğlu Dent-in inventarı (yalnız oxu)
Hesabat (Azərbaycan dilində, 1–2 səhifə + cədvəllər):
- Məqsəd və istifadəçilər (kod və sənədlərdən; bilmirsənsə soruş).
- Stek, qovluq quruluşu, necə qurulur/işlədilir/test olunur (əmrləri işlədib yoxla).
- Məlumat modeli: əsas varlıqlar (pasiyent, qəbul, həkim, ödəniş, xidmət və s. varsa), sahələr, həcm; hansı sahələr PHI/PII.
- Kimlik doğrulama və rollar; üçüncü tərəf inteqrasiyaları; deploy/mühit; test əhatəsi və CI.
- Təhlükəsizlik müşahidələri (sirrlərin yeri, şifrələmə, log-da PHI) — yalnız tapdıqlarını, düzəltmədən yaz.
- Hesabatın sonunda: "bilmədiklərim / soruşmaq istədiklərim" siyahısı.
QERAR QAPISI A: hesabatı mənə göstər və cavabımı gözlə.

### Mərhələ 1: Uyğunluq və boşluq təhlili (TZ-yə görə)
DentaCore-un texniki-tapshiriq.md tələblərinin hər qrupu (FR-AUTH, FR-TEN, FR-PRIV, FR-AUD, FR-ADM, FR-PAT, FR-SCH, FR-CLN, FR-BIL, FR-DSH, FR-RT, FR-SYN, INT, NFR, OPS) üçün cədvəl: 
| Tələb qrupu | DentaCore statusu | Koroğlu Dent-də qarşılığı | Üst-üstə düşmə / ziddiyyət | Qərar variantı |
Ən azı bunları aç: eyni varlığın iki təsviri (pasiyent, qəbul, ödəniş), identifikator və dublikat qaydaları (DentaCore: telefon/FİN heşi), rol modelləri, valyuta/pul dəqiqliyi, vaxt zonası, dil.

### Mərhələ 2: Birləşdirmə variantları və tövsiyə
Aşağıdakı variantlardan Koroğlu Dent-in reallığına uyğun olanları qiymətləndir (qiymət, risk, geri dönüş, müddət, təsir). Variantları əvvəlcədən seçmə; meyarlarla müqayisə et və TÖVSİYƏ ver:
- A. İki sistem qalır, API/hadisə ilə inteqrasiya (SSO + sinxronizasiya).
- B. Koroğlu Dent-in verilənləri DentaCore-a köçürülür, Koroğlu Dent DentaCore-un müştərisinə çevrilir (UI/sayt).
- C. DentaCore-un seçilmiş modulları Koroğlu Dent-ə daxil edilir.
- D. Kod bazalarının tam birləşməsi.
Hər variant üçün: arxitektura sxemi (mətn), identifikasiya/SSO yolu, tenant xəritəsi (Koroğlu Dent bir tenant, yoxsa bir neçə?), pasiyent/qəbul/ödəniş üçün həqiqət mənbəyi, hadisə axını, geri dönüş planı.
QERAR QAPISI B: seçilən variantı mən təsdiqləyənə qədər kod yazma.

### Mərhələ 3: Dizayn
Seçilmiş variant üçün: 
- Kimlik: istifadəçilərin DentaCore Identity-yə xəritələnməsi, parol köçürülmür (heş formatı fərqlidirsə istifadəçi parolu yenidən təyin edir), rol xəritəsi DentaCore icazə kodlarına (patient:read və s.), 2FA hazırda DentaCore-da tamamlanmayıb.
- Məlumat xəritəsi: sahə-sahə cədvəl (mənbə → hədəf), normallaşdırma (telefon E.164, "994" kodu), şifrələmə/blind index tətbiqi, dublikat həlli, etibarsız/natamam qeydlərin siyasəti.
- API: yeni/dəyişən endpoint-lər openapi.yaml üzərində (xəta kodları, icazə, audit).
- Hadisələr: hansı hadisələr hansı istiqamətdə, təkrar emalın qarşısı (inbox), sıra və idempotentlik.
- Qeyri-funksional: performans hədəfləri (DentaCore-da ölçülmüş: texniki-tapshiriq.md 8.2), əlçatanlıq (WCAG 2.2 AA), müşahidə.
- Risklər və azaltma. Dizayn sənədini PR kimi təqdim et (kod yoxdur).
QERAR QAPISI C: dizaynı mən təsdiqləyirəm.

### Mərhələ 4: Verilənlərin köçürülməsi (varsa canlı məlumat)
- Quru sınaq (dry-run) skripti: heç nə yazmır, nə köçürüləcəyini, dublikatları, rədd olunanları hesabat verir.
- İdempotent və təkrar işlədilə bilən; hər partiya sayı və yoxlama cəmi (checksum) ilə; PHI log-lanmır.
- Köçürmədən əvvəl ehtiyat nüsxə və bərpa sınağı; köçürmədən sonra say və nümunə yoxlaması; geri qaytarma planı.
- Əvvəlcə uydurma məlumatla, sonra (mənim açıq təsdiqimlə) real məlumatla.
QERAR QAPISI D: real köçürmədən əvvəl yazılı təsdiqim.

### Mərhələ 5: İmplementasiya (kiçik PR-larla)
Sıra: (1) kontrakt və miqrasiyalar, (2) kimlik/SSO, (3) pasiyent, (4) qəbul, (5) maliyyə, (6) UI/sayt hissəsi, (7) hadisə və sinxronizasiya. Hər PR: unit + inteqrasiya testi (real DB), icazə rədd halı testi, audit testi, API nümunəsi bələdçidə, mutasiya yoxlaması, CI yaşıl.

### Mərhələ 6: Yoxlama və buraxılış
- Qəbul ssenariləri: DentaCore-un ACC-01..10 + birləşməyə xas yeni ssenarilər (məs. Koroğlu Dent-dəki pasiyent DentaCore-da maskalı görünür; eyni pasiyent iki dəfə yaranmır; ödəniş iki sistemdə təkrarlanmır).
- Təhlükəsizlik: sirr skanı, asılılıq auditi, PHI-nin log/metrikada olmaması.
- Buraxılış planı: pilot klinika, geri dönüş meyarı, monitorinq xəbərdarlıqları.
- Son hesabat: nə edildi, nə yoxlandı, nə YOXLANMADI, qalan risklər, növbəti addımlar.

## 5. Hər mərhələdə cavab formatı

1) Qısa xülasə (3–5 cümlə). 2) Nə etdim / nə tapdım (fayl:sətir və ya əmr çıxışı ilə). 3) Yoxlanılıb / yoxlanılmayıb cədvəli. 4) Risklər. 5) Növbəti addım və mənə sualların. Uzun çıxışı fayla yaz və yolunu göstər.

## 6. İndi başla

Yalnız Mərhələ 0-dan başla. Əvvəl mənə aşağıdakı sualları ver (cavabım yoxdursa): Koroğlu Dent nədir və məqsəd nədir; repozitoriya/branch; canlı məlumat və istifadəçi var mı; hansı sistem həqiqət mənbəyi olmalıdır; müddət. Sonra inventarı apar və Qərar Qapısı A-da dayan.
```

---

## Qeydlər

- **Niyə mərhələli və qapılı?** İki real sistemin birləşməsində ən bahalı səhvlər (məlumat itkisi, PHI sızması, ikiqat ödəniş) variant seçilməmiş kod yazılanda və ya real məlumat sınaqsız köçürüləndə olur. Qərar qapıları bunun qarşısını alır.
- **Prompt DentaCore-un nəyini "bildiyini" göstərir:** bu, texniki tapşırıqdakı tələb nömrələrinə və ölçülmüş faktlara əsaslanır (məsələn FR-PAT-02 dublikat aşkarı, FR-BIL-03 idempotent ödəniş). Texniki tapşırıq dəyişəndə promptdakı istinadları yeniləyin.
- **DentaCore-un branch-ı hələ merge olunmayıb** (PR #1). Merge olunandan sonra promptda branch adını default branch ilə əvəz edin.
