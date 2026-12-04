# MORPH-KEM

[English](README.md) · **Русский**

**Исследование математических обратных задач с приоритетом криптоанализа.**

> **GLOBAL NO NOMINATION. Только для исследований. Не используйте для защиты данных.** Проект не выдвинул одностороннюю функцию или постквантовое предположение и не утвердил скрытый ход, схему шифрования с открытым ключом (PKE), механизм инкапсуляции ключей (KEM) или реализацию для практического применения.

## Состояние исследования (4 декабря 2026 года)

- **Поиск математических оснований F0** ведётся в [#208](https://github.com/StanleyLl0yd/morph-kem/issues/208). [Решение о переходе к F0](docs/foundation/F0-independent-foundation-pivot-2026-10-21.md) описывает подход. [Гипотезы H-A, H-B и H-C](docs/foundation/F0-hypothesis-ledger.md) и D0 имеют статус **HOLD**. Planted-TI имеет статус **FROZEN** и служит для сравнения. Критерий **Field 15** пока не пройден.
- **Последние разборы F0** охватывают [реализаторы случайных частичных порядков](docs/foundation/F0-random-order-realizers.md), [инверсию абелевой кучи песка с частично раскрытыми числами срабатываний](docs/foundation/F0-sandpile-clipped-odometer.md), [восстановление трёхдольного гиперграфа по счётчикам пар](docs/foundation/F0-tripartite-hypergraph-pair-margins.md), [восстановление при отсутствующих расстояниях](docs/foundation/F0-turnpike-erasure.md), [восстановление при пропусках и ограниченной погрешности](docs/foundation/F0-turnpike-erasure-triangle-expansion.md), [точное восстановление точек на конечной сетке](docs/foundation/F0-turnpike-finite-grid.md), [восстановление при ограниченной погрешности](docs/foundation/F0-turnpike-bounded-noise.md) и [восстановление точек на окружности](docs/foundation/F0-beltway-cyclic-grid.md). [Проверка диаграмм узлов фиксированного типа](docs/foundation/F0-fixed-knot-reidemeister-sampler-screen.md) остаётся **HOLD**.
- **Каноническая серия N1** ведётся в [#196](https://github.com/StanleyLl0yd/morph-kem/issues/196). Последний этап [N1-59](docs/107-morph-n1-59-hyperbolic-geodesic-no-go.md) завершился аналитическим отклонением в рассмотренной модели. В [реестре этапов](docs/foundation/research-stage-registry.md) **N1-60 свободен**.
- **Успех атакующего** означает нахождение любого свидетеля `y`, который принимает полный исходный верификатор `Verify(P,y)`. До экспериментов нужны безусловный генератор, работающий за полиномиальное время, его фактическое распределение и выполнение всех [15 критериев допуска MORPH-R0](docs/97-morph-r0-cross-line-postmortem.md#11-re-entry-gate-for-any-new-morph-family). Field 15 требует обосновать математическое отличие задачи от известных криптографических предположений.
- **Стратегия 80/20** отводит около 80% работы на поиск независимых математических оснований и 20% на ограниченную проверку HEPMR. [HEPMR #195](https://github.com/StanleyLl0yd/morph-kem/issues/195) имеет статус **BENCHMARK ONLY** до AP103 включительно.

## Результаты и ограничения

- [Карта причин отклонения](docs/foundation/F0-failure-mechanisms.md) связывает отрицательные результаты с их математическими причинами. Отдельно разобраны [связанные наблюдения и ациклические соединения](docs/foundation/F0-residual-core-and-acyclic-join.md), [подъём деформаций над конечными кольцами](docs/foundation/F0-deformation-tower-public-lift-screen.md) и [реализуемость матроидов над конечными полями](docs/foundation/F0-matroid-realization-boundaries.md).
- В [зафиксированном отчёте N1-52](docs/100-morph-n1-status-2026-10-14.md) указаны **593 305** точно проверенных случаев на модельных параметрах и **40** контрольных случаев. Эти числа приведены по историческому отчёту. Последующие заметки F0 содержат аналитические результаты.
- Исторические статусы **N1-19 PARTIAL 19/30**, **N1-23 PARTIAL 9/12** и **N1-26 HOLD/BENCHMARK** сохраняются. Исходные ZIP-архивы N1-46, N1-47 и N1-51 [по-прежнему отсутствуют](https://github.com/StanleyLl0yd/morph-kem/issues/199).
- Сложность в худшем случае, высокая энтропия, тайм-ауты решателей и структурная новизна сами по себе не подтверждают сложность в среднем или постквантовую стойкость.

## Документация

[Обзор](docs/00-overview.md) · [Журнал исследований](notes/research-log.md) · [Сводка криптоанализа](docs/05-cryptanalysis.md) · [Архив результатов и прежний README](docs/archive/README-legacy-2026-10-14.md) · [Дополнительные материалы](docs/supplemental/README.md) · [Правила проекта](AGENTS.md) · [Политика безопасности](SECURITY.md)

MORPH-KEM (Morse Obfuscated Reduction Path KEM) - историческое рабочее название проекта.
