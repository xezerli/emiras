# Avtoservis idarəetmə platforması — dizayn sənədi

Tarix: 2026-12-31. Vəziyyət: **təsdiq edildi** (2026-12-31).

## 1. Məqsəd

Motosiklet, minik maşını, yük maşını, avtobus və xüsusi texnikaya xidmət göstərən servis üçün proqram. İlk istifadəçi konkret bir servisdir. Sonra eyni proqram SaaS kimi başqa servislərə satılır.

Uğur ölçüsü:

- Servis gündəlik işini dəftər və ayrı-ayrı cədvəllər olmadan bu proqramda aparır.
- Maşının qəbulu planşet və ya telefonda bir neçə dəqiqəyə başa gəlir.
- Hər iş kartında kimin nə etdiyi, hansı hissənin getdiyi və nə qədər borc qaldığı görünür.
- İkinci servis koda toxunmadan qoşula bilir.

## 2. Hədəf olmayanlar və qaçılacaqlar

İlk buraxılışda yoxdur: tam mühasibat (balans, vergi uçotu), əməkhaqqı və davamiyyət, AI funksiyaları, ayrıca mobil tətbiqlər, BI, onlayn ödəniş.

Uğursuzluq sayılır: ustanın işini yavaşladan çox klikli ekranlar; bir servisin məlumatını başqasının görməsi; anbar qalığının və ya borcun səhv hesablanması; servisə uyğunlaşdırmaq üçün hər dəfə kod dəyişmək.

## 3. Yanaşmalar

| Yanaşma | Üstünlük | Çatışmazlıq |
|---|---|---|
| **A. Öz veb proqramımız, mərhələli (seçildi)** | Tez işlək hissə, real serviste yoxlama, SaaS-a hazır əsas | Tam modul dəsti sonrakı mərhələlərdə gəlir |
| B. Tam platforma birdən | Hər şey bir planda | İşlək proqram çox gec görünür, səhvlər gec üzə çıxır |
| C. Əvvəl hazır proqram almaq | Tez və ucuz | Öz məhsulun başlanğıcı gecikir |

Bazarda hazır yerli həllər var (EAVTO.AZ, Baktam, 1Cloud.az). Fərqimiz: texnika növünə görə qəbul forması və zədə sxemi, linklə smeta təsdiqi, usta faizi, az kliklə iş.

## 4. Birinci mərhələnin həcmi

**Müştəri və texnika.** Şəxs və ya şirkət, bir neçə telefon, borc və avans. Texnika kartı: növ, dövlət nömrəsi, VIN/şassi, marka, model, il, yanacaq, yürüş və ya motosaat, sahib tarixçəsi, şəkillər. Nömrə və ya VIN ilə bir sahədən axtarış.

**Qəbul.** Texnika növünə görə forma və zədə sxemi (motosiklet, minik, yük/avtobus, xüsusi texnika). Şəkil, yanacaq səviyyəsi, komplektlik, şikayət, müştəri imzası, çap olunan qəbul aktı və QR etiket.

**Baxış.** Növə görə yoxlama siyahısı, hər bənddə vəziyyət (yaxşı / diqqət / təcili), şəkil və qeyd.

**İş kartı.** Şikayətlər, işlər, hissələr, ustalar, iş saatı, endirim, ƏDV, cəm. Hazır iş şablonları.

**Smeta təsdiqi.** Müştəriyə link göndərilir (WhatsApp-a kopyalanır). Müştəri hər işi ayrıca təsdiq və ya rədd edir. Təsdiqdən sonra dəyişiklik yeni təsdiq tələb edir.

**Sex lövhəsi.** Qaldırıcılar və postlar, növbə, usta təyinatı, statuslar.

**Sadə anbar.** Hissə kartı (kod, OEM, barkod, əvəzedici, yer, minimum qalıq), mədaxil, məxaric, iş kartına yazılma, hissənin kənara satışı. Maya dəyəri: orta və ya FIFO.

**Ödəniş.** Nağd, kart, köçürmə; qismən ödəniş, avans, borc; gündəlik kassa; çap olunan hesab.

**Usta faizi.** İşin dəyərindən faizlə hesablanır, aylıq hesabat.

**Hesabatlar və panel.** Günün gəliri, serviste olan texnika, usta işi, borclar, ən çox gedən hissələr, aşağı qalıq.

**Əsas.** İstifadəçilər, rollar, icazələr, audit jurnalı, AZ dili (RU və EN üçün hazır), AZN.

## 5. İş axını və statuslar

Gözləyir → Qəbul edildi → Diaqnostika → Təsdiq gözləyir → Təsdiqləndi → Təmirdə → Keyfiyyət yoxlaması → Hazırdır → Təhvil verildi.

- "Təsdiq gözləyir"-dən "Rədd edildi" mümkündür; rədd edilən iş üçün yalnız diaqnostika haqqı yazıla bilər.
- "Keyfiyyət yoxlaması" uğursuzdursa, iş "Təmirdə"-yə qayıdır.
- "Ləğv edildi" təhvildən əvvəl hər mərhələdə mümkündür; anbardan yazılmış hissələr qaytarılmalıdır.
- Hər status dəyişikliyi kim və nə vaxt ilə birlikdə saxlanır.

## 6. Rollar

Başlanğıc şablonlar: Sahib, Menecer, Qəbulçu, Usta, Anbardar, Kassir. İcazələr modul və əməliyyat üzrə verilir, yeni rol koda toxunmadan yaradılır. Promptdakı digər rollar (rəngsaz, elektrik, mühasib və s.) bu mexanizmlə əlavə olunur. Müştəri yalnız ona göndərilən linki görür.

## 7. Texniki qərarlar

| Sahə | Qərar | Səbəb |
|---|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind, shadcn/ui, TanStack Query | Promptda istənilib |
| Backend | .NET 10 LTS, ASP.NET Core Web API | .NET 9-un dəstəyi bitib |
| Arxitektura | Modul monolit, Clean Architecture; mürəkkəb modullarda DDD | Mikroservis bu mərhələdə əlavə yükdür |
| CQRS | Sadə daxili handler-lər | MediatR kommersiya lisenziyalıdır |
| Verilənlər bazası | Yalnız PostgreSQL, EF Core | İkinci baza ikiqat test deməkdir |
| SaaS ayrılması | Hər cədvəldə servis identifikatoru + PostgreSQL Row-Level Security | Kod səhvi olsa da məlumat qarışmır |
| Canlı yenilənmə | SignalR | Sex lövhəsi |
| Fon işləri | Hangfire | Xatırlatmalar, hesabatlar |
| Fayllar | S3 uyğun saxlama | Şəkil, video, sənəd |
| Kimlik | ASP.NET Identity, JWT + refresh token, sahib üçün 2FA | |
| Quraşdırma | Docker Compose; buludda və ya servisdəki kompüterdə işləyir | Bulud və lokal tələbi |
| Mobil | Veb proqram telefona quraşdırılan (PWA) | Ayrıca tətbiq sonraya |
| Offline | Qəbul və baxış qaralaması offline yazılır, internet gələndə göndərilir; kassa və anbar onlayn | Pul və qalıqda sinxron toqquşması olmasın |

Sonradan əlavə oluna bilər: Redis, ElasticSearch (yalnız ölçü tələb edərsə).

Modullar: Kimlik və icazə, Müştəri, Texnika, Qəbul, İş kartı, Sex, Anbar, Kassa, Hesabat, Bildiriş. Modullar bir-birinin cədvəlinə birbaşa müraciət etmir.

## 8. Əsas məlumat obyektləri

Servis (tenant) → Filial → İstifadəçi/Rol. Müştəri → Texnika (sahiblik tarixçəsi). Qəbul → Baxış → İş kartı → İş sətri / Hissə sətri / Usta təyinatı. Smeta təsdiqi. Hissə → Anbar hərəkəti (qalıq hərəkətlərdən hesablanır). Ödəniş → İş kartı və ya satış. Audit jurnalı.

Pul dəyərləri onluq tiplə saxlanır. Maliyyə və anbar qeydləri silinmir, əks qeydlə düzəldilir.

## 9. Keyfiyyət, təhlükəsizlik, ehtiyat nüsxə

- Domen qaydaları üçün unit test, API üçün real PostgreSQL ilə inteqrasiya testi, əsas axın üçün uçdan-uca test.
- Ayrıca test: bir servisin istifadəçisi digərinin məlumatını heç bir sorğu ilə ala bilmir.
- Gündəlik şifrəli ehtiyat nüsxə, serverdən kənarda saxlanma, ayda bir bərpa sınağı.
- HTTPS, parol hash-i, giriş cəhdi məhdudiyyəti, fayl yükləmə yoxlaması.

## 10. Mərhələlər

1. **Əsas:** layihə quruluşu, giriş, rollar, servis ayrılması, audit.
2. **Qəbul axını:** müştəri, texnika, qəbul, baxış.
3. **İş:** iş kartı, smeta təsdiqi, sex lövhəsi.
4. **Pul və anbar:** anbar, ödəniş, usta faizi, hesabatlar. Serviste sınaq.
5. **SaaS:** abunə, yeni servis qeydiyyatı, idarə paneli, Excel/1C-dən köçürmə.
6. **İnteqrasiyalar:** WhatsApp, SMS, Telegram, e-qaimə, onlayn kassa, 1C.
7. **Geniş modullar:** park idarəsi, sığorta və kuzov, satınalma, HR.
8. **AI və mobil tətbiqlər.**

Promptdakı modullar silinmir, bu ardıcıllıqla gəlir. 30 sənəd mərhələlərlə yazılır: hər mərhələdən əvvəl o mərhələnin tələbləri, məlumat modeli, diaqramları, API-si və ekranları hazırlanır.

## 11. Fərziyyələr (yoxlanmalıdır)

1. Bir filial, təxminən 10 nəfərə qədər işçi.
2. Servisdə internet əsasən işləyir.
3. Ehtiyat hissəsi həm təmirdə işlənir, həm də kənara satılır.
4. Ustaya işin dəyərindən faiz verilir.
5. Birinci mərhələdə fiskal çek və e-qaimə proqramdan kənarda vurulur.

## 12. İcraçının ixtiyarında qalanlar

Kitabxana seçimi (UI komponentləri, PDF, barkod), qovluq daxili quruluş, API ad qaydaları, ekran düzülüşünün detalları.

## 13. Açıq qalanlar

- Kod üçün ayrıca repozitoriya (təklif olunur; bu repozitoriya 1C faylları üçündür).
- Server və domen: serviste sınaqdan əvvəl seçilməlidir.
