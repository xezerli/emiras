# SQL-dən məlumat (ВыборкаИзSQL) — 1C xarici emal

SQL Server-dəki 1C bazasından (`Srvr="1csrv" Ref="test_baza"`, konfiqurasiya `E_MIRAS_2.1.2.9`)
məlumat oxumaq üçün emal. Yalnız **oxuyur** (SELECT / WITH); INSERT/UPDATE/DELETE/EXEC/INTO və s. bloklanır.

## Emalı yığmaq (bir dəfə)

1. Konfiqurator → *Fayl → Yenisi → Xarici emal*. Ad: `SQLMəlumat`.
2. *Formalar → Əlavə et* → idarə olunan forma (boş qalsın, heç nə yaratmayın).
3. Formanın modulunu açın, bütün məzmunu silin və `ФормаОсновная.bsl` faylının məzmununu yapışdırın.
4. `.epf` kimi yadda saxlayın. 1C:Enterprise-da *Fayl → Aç* ilə açın.

Rekvizitlər, düymələr və cədvəllər forma açılanda koddan avtomatik yaranır.

## İstifadə

1. **Qoşulma**: Server `1csrv`, Baza `test_baza` (default), login/parol və ya «Windows autentifikasiya».
   *Qoşulmanı yoxla* ilə sınayın.
2. **MetaData.csv yüklə** (və istəsəniz **enums.csv yüklə** — siyahı dəyərləri adla göstərilsin).
3. Soldakı siyahıdan cədvəli **iki dəfə klik** edin (məs. `Справочники\Контрагенты`) — sağda sahələr çıxır.
4. Lazım olan sahələri seçin → **Seçilənlərdən SQL yarat** → **İcra et**.
5. SQL mətnini əllə də yaza bilərsiniz. `{Справочники\Контрагенты}` yazsanız, `dbo.[_Reference63]` ilə əvəz olunur.
   Cədvəl nəticəsini Excel-ə: cədvəldə sağ klik → *Siyahını çıxar*.

## Qeydlər

- Sorğu **serverdə** (`ADODB.Connection` COM) işləyir → 1C serveri Windows olmalı, SQL Server-ə çatmalıdır.
  Provider: `SQLOLEDB` (yoxdursa `MSOLEDBSQL`).
- 1C-nin SQL-də saxlama xüsusiyyətləri generator tərəfindən nəzərə alınır: Булево = `binary(1)`,
  tarixlər +2000 il sürüşmüş, istinadlar `binary(16)` → 1C GUID formasına çevrilir.
- Cavab dəyərləri mətn kimi göstərilir. Çox böyük cədvəllərdə «Maks. sətir sayı» limiti var (default 1000).
- Təhlükəsizlik üçün mümkünsə yalnız oxuma hüququ olan SQL login istifadə edin.
