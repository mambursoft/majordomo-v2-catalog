# Состояние работ

Документ обновляется по мере выполнения плана.

## Ядро MajorDoMo

Все открытые PR mambursoft находятся в состоянии MERGEABLE/CLEAN.

| Направление | PR |
|---|---|
| Виджеты | #1352, #1354, #1355, #1356, #1357 |
| Редактор кода | #1364, #1365, #1366, #1367, #1369 |
| Системные ошибки | #1368 |
| Устройства и сцены | #1377, #1378 |
| Прочее | #1265, #1266, #1310, #1345, #1349 |

## gptchat

- PR #16: примеры прямого вызова API расширены.
- PR #17: метод `auditCode()` возвращает ответ модели.

## Автоматизация GitHub

| Приоритет | Тикет |
|---|---|
| Важно | #1370, #1371 |
| Желательно | #1372, #1373 |
| Опционально | #1374, #1375, #1376 |

## Маркет Connect

Все публичные модули добавлены в каталог Connect. Первоначальная партия из 9 дополнений отправлена на модерацию: Icons, Google Location v2, Solar Planner, TabCalorie, MQTT v2, Tuya v2, Xiaomi miIO v2, Meter Upload v2, Presence v2. Опубликованы также карточки OnCharger EVSE (ID 363) и Wall Panel (ID 364). Репозиторий каталога является документацией и не является отдельным модулем.

## Анализ публикаций Connect

Отчёт и предложения сообществу: https://github.com/sergejey/majordomo/issues/1386

Первый модуль по результатам анализа: https://github.com/mambursoft/majordomo-meter-upload-v2
## Релизы

Тег `v2.0.0` создан для MQTT v2, Tuya v2, Xiaomi miIO v2, Google Location v2 и каталога. Архивы публикуются GitHub Actions автоматически.

## Ожидает внешних действий

- Мейнтейнеры: review открытых PR (напоминания отправлены).
- Второй пилот: запрошения на репозитории отправлены повторно, принимаются после входа в GitHub.
- Публикация каталога на Connect/форуме требует входа в учётную запись mambur.

## Публикация

Тексты для форума и карточек Connect подготовлены в `docs/CONNECT_POST.md` и `docs/CONNECT_ADDON.md`.

Анонс опубликован в блоге Connect: https://connect.smartliving.ru/profile/11772/blog726.html

Публикация карточек дополнений выполняется через раздел «Мои дополнения» после входа в учётную запись.

## CI

Невалидный YAML в `majordomo-solarPlanner` исправлен: проверка `modinfo.json` вынесена в `tests/validate_modinfo.php`. Последний workflow завершился успешно.

Всем модулям добавлен workflow `build-package.yml`: при каждом push и pull_request собирается архив и публикуется как artifact. Для `majordomo-solarPlanner` используется существующий `build_package.py`.

Аналогичные предложения отправлены upstream:

- `sergejey/majordomo` #1380
- `sergejey/majordomo_gptchat` #18
- `Anisan/majordomo-backup` #12
- `sergejey/majordomo-mqtt` #61
- `fandaymon/majordomo-tuya` #21
- `skysilver-lab/majordomo-xiaomimiio` #29

## Мониторинг

Монитор GitHub запускается через `pwsh`: интервал 1 час днём и 4 часа ночью (23:00 и 03:00). Он проверяет репозитории: issue, PR, комментарии, ревью, коммиты и релизы.