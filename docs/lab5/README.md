# Лабораторная работа № 5 — Моделирование динамического поведения SportSpot (UML)

Проект: **SportSpot** — веб-сервис онлайн-поиска, бронирования и оплаты спортивных площадок (Java 21, Spring Boot 3.3, PostgreSQL 16, React 18).
Автор: П. С. Шмыгин, гр. 450503 (БГУИР, кафедра ЭВМ).

## Состав материалов

- [Глоссарий предметной области](glossary.md) — табличное определение ключевых терминов и их связь с UML-диаграммами.
- [Дополнительные спецификации](supplementary-specs.md) — сквозные бизнес-правила, нефункциональные ограничения и критерии проверки.
- [Спецификация актёров и прецедентов](use-cases.md) — краткие роли актёров и полные потоки событий (UC-01–UC-09).
- [Архитектурное решение ADR-0008](../../adr/0008-uml-dynamic-behavior.md) — обоснование структуры UML-модели, связей `<<include>>`, `<<extend>>` и обобщения актёров.

## Комплект UML-диаграмм (`uml/`)

| Код | Диаграмма | PlantUML | PNG | PDF |
|---|---|---|---|---|
| UC-01 | Диаграмма вариантов использования | [use-case.puml](uml/use-case.puml) | [use-case.png](uml/use-case.png) | [use-case.pdf](uml/use-case.pdf) |
| AD-01 | Диаграмма активности (оформление брони и сплит-оплата) | [activity.puml](uml/activity.puml) | [activity.png](uml/activity.png) | [activity.pdf](uml/activity.pdf) |
| SM-01 | Диаграмма состояний бронирования (`Booking`) | [state-machine.puml](uml/state-machine.puml) | [state-machine.png](uml/state-machine.png) | [state-machine.pdf](uml/state-machine.pdf) |
| SD-01 | Диаграмма последовательности (защита от овербукинга) | [sequence.puml](uml/sequence.puml) | [sequence.png](uml/sequence.png) | [sequence.pdf](uml/sequence.pdf) |

## Воспроизводимая пересборка диаграмм

Общее оформление всех схем задаётся файлом [uml/_style.iuml](uml/_style.iuml). Из корня репозитория диаграммы пересобираются командой:

```bash
plantuml -tpng docs/lab5/uml/*.puml
plantuml -tpdf docs/lab5/uml/*.puml
```
