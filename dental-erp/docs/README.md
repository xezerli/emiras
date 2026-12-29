# Sənəd indeksi

## Mərhələ sənədləri (ardıcıllıqla)

| № | Sənəd | Məzmun |
|---|---|---|
| 0 | [00-analysis](00-analysis.md) | Tələblərin analizi |
| 1 | [01-architecture](01-architecture.md) | Arxitektura (§12 ilkin plandır; real qərarlar [adr/](adr/README.md)-dədir) |
| 2 | [02-database-design](02-database-design.md) | Verilənlər bazası |
| 3 | [03-api-specification](03-api-specification.md) | API spesifikasiyası |
| 4 | [04-ui-wireframes](04-ui-wireframes.md) | UI wireframe-lər |
| 5 | [05-ux-flow](05-ux-flow.md) | UX axınları |
| 6 | [06-folder-structure](06-folder-structure.md) | Qovluq quruluşu |
| 7 | [07-source-code](07-source-code.md) | Mənbə kodu, dilimlər |
| 8 | [08-testing](08-testing.md) | Test strategiyası və nəticələr |
| 9 | [09-deployment](09-deployment.md) | Deploy, CI/CD, monitorinq, backup |
| 10 | [10-documentation](10-documentation.md) | Bu mərhələnin hesabatı |
| — | [texniki-tapshiriq](texniki-tapshiriq.md) | **Texniki tapşırıq (TZ)**: hazırlanmış hissənin tələbləri, qəbul meyarları, qurulmayanlar |
| — | [prompts/koroglu-dent-birlesdirme](prompts/koroglu-dent-birlesdirme.md) | Koroğlu Dent ilə birləşdirmə üçün prompt (TZ əsasında) |
| — | [prompts/professional-dental-erp-master-prompt](prompts/professional-dental-erp-master-prompt.md) | Peşəkar stomatoloji ERP üçün master prompt (sıfırdan və ya davam) |

## Bələdçilər

| Auditoriya | Sənəd |
|---|---|
| Real vəziyyət | [STATUS](STATUS.md) |
| Klinika işçisi | [guides/user-guide](guides/user-guide.md) |
| API istifadəçisi | [guides/api-guide](guides/api-guide.md) |
| Developer | [guides/developer-guide](guides/developer-guide.md) |
| Təhlükəsizlik/məxfilik | [guides/security-and-privacy](guides/security-and-privacy.md) |
| Qərarlar | [adr/](adr/README.md) |

Bütün keçidləri `python3 tests/docs/check-docs.py` yoxlayır (CI-də də işləyir).
