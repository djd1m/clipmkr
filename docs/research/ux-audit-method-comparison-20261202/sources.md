# Первичные источники сравнения

Срез Clipmkr `55609a7964b851c6b79f4cdaf09d797ad70501b2`; Суфлёр `1dc334e4057f293b372af8cd73ebf7f04df3f96b`. Источники прочитаны 2 декабря 2026 года. Даты и результаты внутри документов относятся к их историческим запускам.

| Вопрос | Источник |
|---|---|
| Что уже выпущено в Clipmkr | [Поставка 6 ноября](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/features/ux-simplification/delivery-status.md#L3); [изменения компонентов](https://github.com/djd1m/clipmkr/commit/71198de2efee23c702d877a28d4e4e0721cb702c) |
| На чём основан поздний аудит | [UX-001: исходный отзыв и четыре узла](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/docs/research/ux-default-actions/README.md#L7) |
| Почему макет отклонён | [Решение владельца](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/docs/research/ux-default-actions/owner-feedback-20261125.md#L5) |
| Что было в отвергнутом сравнении | [Опубликованное сравнение](https://djd1m.github.io/clipmkr/mockups/ux-default-actions-comparison-20261124/); локально прочитаны `docs/design/2026-11-24-ux-comparison.md` и `comparison-assets/{before,after}/record-ready-dark-390.png` из worktree `feat/ux-default-actions-20261124`, HEAD `699b6d72289d9f6c01f7a7ba096efe62189d870e` |
| Какие операционные гипотезы уже найдены | [Подсчёт действий и ограничения](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/docs/research/ux-default-actions/task-efficiency-20261125.md#L5) |
| Какой макет остаётся отдельным кандидатом | [«Скачать все готовые»: требования и статус](https://github.com/djd1m/clipmkr/blob/96767fba8ca90c0c361203fefb4087508771e02d/features/download-ready-clips/01_requirements.md); [интерактивное предложение](https://djd1m.github.io/clipmkr/mockups/download-ready-clips-20261125/) |
| Что выводится в списке записей | [VideoList](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/apps/web/src/app/videos/VideoList.tsx#L4) |
| Какие действия редактирования уже есть | [ClipCard](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/apps/web/src/app/clips/ClipCard.tsx#L83) |
| Есть ли уже планы исследования удобства | [Пилот синтетического QA](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/docs/research/synthetic-user-qa/clipmkr-pilot-plan.md); [UMUX-Lite: измерение и границы](https://github.com/djd1m/clipmkr/blob/55609a7964b851c6b79f4cdaf09d797ad70501b2/docs/research/synthetic-user-qa/umux-lite/measurement-plan.md) |
| Как устроен аудит Суфлёра | [Альбом U01–U09](https://github.com/djd1m/rag-sales-chatbase/blob/1dc334e4057f293b372af8cd73ebf7f04df3f96b/docs/ui-ux/chatbase-comparison-2026-11-25/README.md); [метод и первоисточники](https://github.com/djd1m/rag-sales-chatbase/blob/1dc334e4057f293b372af8cd73ebf7f04df3f96b/docs/ui-ux/chatbase-comparison-2026-11-25/research.md) |
| Что именно измерялось | [measurements.json](https://github.com/djd1m/rag-sales-chatbase/blob/1dc334e4057f293b372af8cd73ebf7f04df3f96b/docs/ui-ux/chatbase-comparison-2026-11-25/measurements.json) |
| Что стало требованиями и приложением | [FR-1…FR-9](https://github.com/djd1m/rag-sales-chatbase/blob/1dc334e4057f293b372af8cd73ebf7f04df3f96b/features/sufler-ui-modernization/01_requirements.md); [реальные Next-экраны](https://github.com/djd1m/rag-sales-chatbase/blob/1dc334e4057f293b372af8cd73ebf7f04df3f96b/docs/ui-ux/modernization-validation-2026-11-25/README.md) |
| Что опубликовано и что выключено | [Протокол выпуска r6](https://github.com/djd1m/rag-sales-chatbase/blob/1dc334e4057f293b372af8cd73ebf7f04df3f96b/features/customer-trust/07_code_changes/release-validation.md#L1) |

Внешние методические рекомендации здесь не переаттестуются: предмет исследования — сравнение двух выполненных работ и их собственных доказательств, а не новый обзор всего рынка. Пользовательские медиа, адреса аккаунтов, ключи и подписанные S3 URL в пакет не включаются.
