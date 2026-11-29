# Task 4. План миграции

Переход от промежуточного контура трёх месяцев к ландшафту двенадцати месяцев: этапы, cutover клиентских данных, риски и технологический радар.

Источники: [описание кейса](../01-about.md), [постановка Task4](01-goal.md), результаты Task1, Task2 и Task3.

## Состав

- [migration-target-state.md](migration-target-state.md) — что остаётся, что выводится, какие данные и потоки переключаются, критерии завершения.
- [migration-plan.md](migration-plan.md) — десять этапов по зависимостям. Длительность между тремя и двенадцатью месяцами не назначена.
- [cutover-plan.md](cutover-plan.md) — cutover клиентских данных: подготовка, freeze, выгрузка, загрузка, сверка, переключение, фолбэк, мониторинг.
- [migration-risks.md](migration-risks.md) — риски перехода. Вероятность «высокая» только там, где расхождение уже названо источниками.
- [tech-roadmap.md](tech-roadmap.md) — зоны Adopt, Trial, Assess и Hold.
- [diagrams/migration-stages.puml](diagrams/migration-stages.puml) — зависимости этапов. Картинка: [diagrams/migration-stages.png](diagrams/migration-stages.png).
- [diagrams/customer-cutover.puml](diagrams/customer-cutover.puml) — шаги cutover и ветка фолбэка. Картинка: [diagrams/customer-cutover.png](diagrams/customer-cutover.png).

## Архитектурные решения

- [ADR 0008](../ADR/0008-migration-sequence.md) — к двенадцати месяцам выведены RB CRM, RB Core, RB Cards, RB Loans, RB DWH, RB BI и point-to-point. История RetailBank забирается до вывода RB DWH. Кросс-ссылка клиента остаётся в MDM. RB CRM выключается после снятия F17.
- [ADR 0009](../ADR/0009-customer-cutover.md) — cutover переключает ввод клиента RetailBank на FU CRM. Freeze не останавливает платежи. Фолбэк возвращает F02 и F04.
- [ADR 0010](../ADR/0010-tech-radar.md) — зоны радара. Платформу ADR 0006 это решение не меняет.

Предыдущие решения: [ADR 0001](../ADR/0001-key-entities.md), [ADR 0002](../ADR/0002-storage-types.md), [ADR 0003](../ADR/0003-no-graph-database.md), [ADR 0004](../ADR/0004-master-systems.md), [ADR 0005](../ADR/0005-interim-flows.md), [ADR 0006](../ADR/0006-target-platform.md), [ADR 0007](../ADR/0007-operation-star.md).

## Пробелы

Сводка того, что записано в артефактах Task4. Новых значений здесь нет.

- Длительность этапов между тремя и двенадцатью месяцами не задана.
- Пороги сверки, мониторинга, простоя и признак ошибки для фолбэка не заданы. Алгоритм контрольной суммы не назначен. Средство резервного копирования и RPO не заданы.
- Состав правил сопоставления клиента и состав атрибутов freeze не заданы.
- Взаимный порядок миграции RB Cards и RB Loans не задан.
- Способ открыть счёт в RB Core клиенту, заведённому после cutover только в FU CRM, не задан.
- Система-источник продукта, отделения и сегмента не названа. Эти справочники не мигрируются.
- Система обращений RetailBank не названа и в перечень вывода не входит.
- Перечень партнёрских интеграций не задан. Снимается point-to-point как класс связей.
- Срок вывода частичного Data Lake FinUnion не задан.
- Критерий перехода технологий из Trial в Adopt не задан. Состав синхронных сценариев на ESB не задан.
- Data Owner не назначен.

Кейс включает в финальное состояние план отключения дублирующих систем и не задаёт срок каждой. Схема задания 3 эти системы не показывает. Граница «к двенадцати месяцам названные дубли выведены» зафиксирована в ADR 0008 как решение этой части.

## Диаграммы

PNG собирается из PlantUML рядом с исходником:

```bash
bash tools/convert-puml.sh Task4/diagrams/migration-stages.puml Task4/diagrams/customer-cutover.puml
```
