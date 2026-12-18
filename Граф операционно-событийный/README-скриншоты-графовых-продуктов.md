# Скриншоты графовых продуктов

Скриншоты интерфейсов из десяти продуктов для референса операционно-событийного графа. Состояние «свернуто / раскрыто» сохранено отдельно там, где его показывает источник. Снимки не дорисовывались; рамки и другие пометки исходников отмечены в примечаниях.

| Продукт | Файлы | Что показано и ограничения кадра | Источник |
|---|---|---|---|
| **Snowflake Snowsight** | [Граф lineage](./Snowflake-Snowsight__Lineage.png) | Граф lineage и управление показом соседних объектов. Изображение показывает область графа, без всей навигации Snowsight. | [Документация: Data Lineage](https://docs.snowflake.com/en/user-guide/ui-snowsight-lineage) |
| **Databricks Unity Catalog** | [Граф lineage](./Databricks-Unity-Catalog__Lineage.png) | Узлы таблиц и materialized views с полями и связями; кадр области графа, без всей навигации приложения. | [Документация: Lineage in Unity Catalog](https://docs.databricks.com/aws/en/data-governance/unity-catalog/data-lineage) |
| **Kuberno Kube Kanvas** | [Раскрытые ветви](./Kuberno-Kanvas__Развёрнутые-ветви.webp), [фильтры](./Kuberno-Kanvas__Фильтр.webp) | Кадр с фильтрами показывает рабочее окно Kube. Изображение раскрытых ветвей — составная иллюстрация кейса с двумя состояниями диаграммы и визуальным указателем, а не чистый снимок одного состояния. | [Кейс Synergy Codes](https://www.synergycodes.com/portfolio/data-visualization-tool-for-corporate-entities-management) |
| **Apromore** | [Process Discoverer](./Apromore__Process-Discoverer.png) | Полное окно Process Discoverer с процессной картой, настройками overlay и метриками. В исходном снимке документации есть красная рамка-подсветка числа вариантов. | [Документация Apromore](https://documentation.apromore.org/discovery/discovermodel.html) |
| **ChartDB** | [ER-диаграмма](./ChartDB__ER-Diagram.jpg) | Окно редактора схемы данных: боковая панель, таблицы и связи на canvas. | [Страница ChartDB в G2](https://www.g2.com/products/chartdb/reviews?page=2) |
| **Dagster Asset Graph** | [Asset Graph](./Dagster__Asset-Graph.png) | Рабочая область Global Asset Lineage с навигацией, списком групп и графом активов. | [Документация Dagster: Asset selection](https://docs.dagster.io/guides/build/assets/asset-selection-syntax) |
| **Qlik Talend Data Catalog — Lineage** | [Lineage diagram](./Qlik-Talend-Data-Catalog__Lineage.png) | Окно lineage с панелью деталей, настройками трассировки и ветвлением зависимостей. | [Документация Qlik Talend: Lineage](https://help.qlik.com/talend/en-US/talend-data-catalog/Cloud/user-guide/analyze/lineage/) |
| **Node-RED + Groupflow** | [Развёрнутая группа](./Node-RED-Groupflow__Expanded.png), [свёрнутая группа](./Node-RED-Groupflow__Collapsed.png) | Два состояния группы с подписанными входами и выходом. Источник показывает область редактора крупным планом, не весь экран; изображения разного разрешения. | [Карточка Groupflow](https://flows.nodered.org/node/node-red-contrib-groupflow) |
| **n8n Canvas Groups** | [Развёрнуто](./n8n-Canvas-Groups__Expanded.jpeg), [свёрнуто](./n8n-Canvas-Groups__Collapsed.jpeg) | Два состояния canvas-групп в одном рабочем процессе; официальная публикация команды n8n от 6 июля 2026 года. | [Анонс Canvas Groups](https://community.n8n.io/t/announcing-canvas-groups-expand-and-collapse-node-groups/302304) |
| **Windmill Flow Groups** | [Flow Editor](./Windmill__Flow-Editor.webp) | Полное окно редактора flow. В этом кадре группы не показаны; наличие сворачиваемых групп подтверждает [документация](https://www.windmill.dev/docs/flows/flow_editor), но снимка их свёрнутого состояния в использованном источнике нет. | [Документация: Flow editor](https://www.windmill.dev/docs/flows/editor_components) |

## Даты и точность

- Дата публикации явно известна для анонса n8n (6 июля 2026 года). Для большинства страниц документации источники обновляются без отдельной даты создания каждого скриншота, поэтому дата самого кадра неизвестна.
- Скриншоты показывают интерфейсы продуктов, но функции различаются: lineage-карты и asset graph помогают анализировать связи, а Node-RED Groupflow, n8n и Windmill иллюстрируют сворачиваемые группы потока.
- Изображения, где показана только рабочая область графа, помечены в таблице; они не являются полным экраном приложения.

