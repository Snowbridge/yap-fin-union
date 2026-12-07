# Task 3. Целевая архитектура данных

Целевая платформа объединённого банка через двенадцать месяцев: операционный контур, PostgreSQL DWH, Lakehouse на Iceberg, пайплайны, каталог и доменные data-продукты.

Источники: [описание кейса](../01-about.md), [постановка Task3](01-goal.md), результаты Task1 и Task2.

## Состав

- [target-data-architecture.md](target-data-architecture.md) — компоненты и связи горизонта двенадцати месяцев.
- [architecture-options.md](architecture-options.md) — сравнение DWH на PostgreSQL, Lakehouse и Data Mesh. Выбор — гибрид.
- [dwh-lakehouse.md](dwh-lakehouse.md) — что остаётся в PostgreSQL, что попадает в Iceberg, роль Trino, ограничения.
- [data-pipelines.md](data-pipelines.md) — пайплайны P1–P7, включая простой batch в PostgreSQL на три месяца, повтор истории и batch событий RB Cards.
- [analytical-model.md](analytical-model.md) — звезда операций.
- [data-products.md](data-products.md) — пять доменных data-продуктов и связь с BIAN.
- [diagrams/to-be-context.puml](diagrams/to-be-context.puml) — контекст целевого ландшафта. Картинка: [diagrams/to-be-context.png](diagrams/to-be-context.png).
- [diagrams/operation-star.puml](diagrams/operation-star.puml) — звезда. Картинка: [diagrams/operation-star.png](diagrams/operation-star.png).

## Архитектурные решения

- [ADR 0006](../ADR/0006-target-platform.md) — гибрид PostgreSQL и Iceberg/Trino. Kafka на двенадцать месяцев несёт только события карточных операций. Airflow оркестрирует batch. FinUnion ESB остаётся интеграционным слоем. Data Mesh платформой не становится.
- [ADR 0007](../ADR/0007-operation-star.md) — звезда операций в PostgreSQL. Меры — сумма и валюта, ось — дата операции.

Предыдущие решения: [ADR 0001](../ADR/0001-key-entities.md), [ADR 0002](../ADR/0002-storage-types.md), [ADR 0003](../ADR/0003-no-graph-database.md), [ADR 0004](../ADR/0004-master-systems.md), [ADR 0005](../ADR/0005-interim-flows.md).

## Пробелы

Сводка того, что записано в артефактах Task3. Новых значений здесь нет.

- Именный сотрудник владельца и именный Data Steward внутри Data Office не названы. Направление-владелец назначено.
- Объём, частота, формат сообщения и SLA не заданы.
- Форматы даты, суммы и валюты и кратности связей не заданы.
- Система-источник продукта, отделения и сегмента не названа. До её появления отчёт идёт кодом продукта книги. Справочный MDM без этих справочников не завершается.
- Домен BIAN карточной операции, события, тарифа и сегмента не назван. Версия BIAN не задана.
- Состав полей события карточной операции и состав метаданных каталога не заданы.
- Синхронный поток на ESB не задан.
- События клиентских каналов источники не описывают. Предмет архива не назван.
- План отключения систем RetailBank этот комплект не содержит. На диаграмме двенадцати месяцев этих систем нет.
- Допустимое расхождение проверок качества не задано. Правила сопоставления заданы в ADR 0004.

## Диаграммы

PNG собирается из PlantUML рядом с исходником:

```bash
bash tools/convert-puml.sh Task3/diagrams/to-be-context.puml Task3/diagrams/operation-star.puml
```
