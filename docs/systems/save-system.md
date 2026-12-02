---
title: Система сохранений
tags:
  - save-system
  - persistence
  - data-formats
  - ui
---

# Система сохранений

Слотовые сейвы в текстовых файлах: три слота `save1`–`save3` в `working_directory`, UI выбора слота (`obj_saveManager`), атомарная запись (`scr_saveSave`), версионируемый разбор (`scr_saveLoad`) и общий счётчик времени (`game_state.dat`).

!!! abstract "Кратко"
    - 3 слота + сейвпоинт `obj_save` в мире + экран `rm_savesSelect` с `obj_saveManager`.
    - Формат v3: 14 позиционных строк, атомарная запись через `.tmp`, миграция v1/v2.
    - Подводный камень: ни перезапись, ни удаление слота не спрашивают подтверждения.

## Обзор

- **Слоты**: фиксированный список `["save1", "save2", "save3"]`, единый источник: `scr_save_slot_names()` в `scr_saveLoad.gml`. Файл слота: `working_directory + <slot> + ".txt"`.
- **`global.current_save_slot`**: слот, в который сессия реально сохранена. **`global.last_played_save_slot`**: последний использованный, персистится в `game_state.dat`.
- **Точки входа**: сейвпоинт `obj_save` в игровых комнатах (запись), комната `rm_savesSelect` с инстансом `obj_saveManager` (загрузка из главного меню), быстрый сейв по `F7` (только debug).
- **Полный сброс**: `scr_resetGameToDefault()` удаляет все `save*.txt`, `game_state.dat`, выставляет `global.clean_state = true` и завершает игру через `game_end()`.

## UI слотов: `obj_save` и `obj_saveManager`

### `obj_save`: сейвпоинт в мире

Наследник `par_interactable`. В `Step_0` при нажатии `confirm` и маркере игрока (`global.obj_player.marker_id`) внутри bbox (без `scr_checkUIBlocking`):

- регистрирует взаимодействие в `global.__interacted_targets` (лимит 32 записи);
- при заполненных `dialogue_filename`/`dialogue_node` запускает Yarn-диалог через `readDialogue` и открывает `obj_saveManager` (`mode = SAVEMENU_MODE.SAVE`) после закрытия окна (`__waiting_dialogue_close`); без диалога — в том же кадре.

Пример привязки: сейвпоинт `inst_16C5AFF2` в `rm_road_curve` вызывает `fountain.yarn` → ноду `RM_002: SAVEPOINT`. Нода задаёт только текстовое вступление; меню записи открывает сам `obj_save` после закрытия диалога.

### `obj_saveManager`: меню слотов

Режим — enum `SAVEMENU_MODE` (`LOAD`/`SAVE`), объявленный в `scr_saveLoad.gml`. Инстанс `inst_saveManager` лежит в `rm_savesSelect` и работает в режиме `LOAD` (дефолт в `Create_0`); режим `SAVE` выставляет `obj_save` уже после Create, поэтому стартовый фокус вычисляется отложенно на первом Step (`__focus_pending`).

**Ввод**: через `scr_ui_read_actions` + `scr_ui_nav_vertical` (круговая навигация):

| Действие | Клавиша по умолчанию | Поведение |
|----------|----------------------|-----------|
| `up`/`down` | стрелки | выбор слота, звук `move` |
| `confirm` | `Enter`/`Z` | `SAVE` → `scr_saveSave()` в выбранный слот; `LOAD` → `scr_saveLoad()` для занятого слота или `scr_defaultLoad()` для пустого |
| `delete` | `B` (геймпад: Select) | только в `LOAD`: удаляет файл слота без подтверждения |
| `back` | `X` (геймпад: B/Circle; `Esc` — жёсткий алиас UI) | закрывает меню; в `LOAD` дополнительно `room_goto(rm_roomMenu)` |

!!! warning "Подтверждений нет"
    Ни перезапись занятого слота, ни удаление не требуют подтверждения: операции выполняются сразу по `confirm`/`delete`.

!!! note "Подсказка в игре"
    `Draw_64` выводит подсказку «Esc/X - назад». Действие `back` по умолчанию привязано к `X` (слот 1) и `gp_face2` (слот 2); `Esc` срабатывает через жёсткий алиас `back` в UI-контексте, поэтому и `Esc`, и `X` меню закрывают.

**Стартовый фокус** (`Step_0`): в `SAVE`: `global.current_save_slot` или первый слот; в `LOAD` по приоритету: dev-load (только `global.debug` и настройка `devload_focus`) → `current_save_slot` → `last_played_save_slot` → первый существующий сейв.

**Дополнительное поведение и заметки аудита:**

- Пустой слот в `LOAD` запускает «новую игру»: `scr_defaultLoad()` сбрасывает сессию и ведёт в `rm_uphill_school` (377, 187, `DIR.DOWN`).
- При неудаче сейва/загрузки `current_save_slot` откатывается, играется `back`, выводится `"Save failed"`/`"Load failed"`.
- Удаление слота перекидывает `current_save_slot`/`last_played_save_slot` на первый живой слот (или первый слот списка).
- В `debug` виден пункт `DEV-LOAD` → `rm_devLoad`; у занятых слотов внизу рамки рисуются координаты `x, y` (накладываются поверх текста/времени слота).
- Отрисовка в `Draw_64`: Scribble-текст, рамка `spr_saveUI`, имя комнаты или «Сейв N», строка playtime; низкий контраст `#762828` текста выделения на рамке `#762828` отмечен как визуальный дефект (`S08-07`).

**Кэш метаданных.** `obj_Init` при старте прогревает `global.__save_slot_metadata_cache` «шапками» всех слотов через `scr_save_read_metadata`. Меню берёт данные из кэша (`variable_clone`, чтобы не мутировать кэш) с fallback на чтение файла; после записи/удаления слота кэш синхронизируется явно.

```mermaid
sequenceDiagram
    participant UI as obj_saveManager
    participant SS as scr_saveSave
    participant SL as scr_saveLoad
    participant FS as save*.txt / game_state.dat
    UI->>SS: confirm на слоте
    SS->>FS: запись в .tmp → file_rename (атомарно)
    UI->>SL: confirm на занятом слоте
    SL->>FS: чтение + валидация в локальные
    SL->>SL: применить глобалы (битый файл отклонён)
    SL->>SL: finish_cutscene → очистка → room_goto + __dev_spawn
```

## Запись: `scr_saveSave()`

Пишет состояние сессии в `global.current_save_slot`. Возвращает `false` без побочных эффектов, если слот пустой или нет живого `obj_player`.

**Атомарная запись.** Файл пишется в `<slot>.txt.tmp`; старый сейв удаляется только после `file_text_close`, затем `file_rename` поверх (fallback: `file_copy` + `file_delete`). При исключении внутри записи `.tmp` удаляется: битый файл никогда не попадает на место рабочего.

**Формат** — позиционный, строго append-only: новые поля добавляются только перед строкой версии. `#macro SAVE_FORMAT_VERSION 3` пишется последней строкой.

| Строка | Содержимое |
|--------|------------|
| 1–3 | `x`, `y`, `facing_direction` игрока |
| 4 | имя комнаты |
| 5 | `global.__save_playtime_seconds` |
| 6 | JSON инвентаря (`inventory_serialize(global.inventory)`) |
| 7–8 | индексы экипировки в инвентаре (`-1` = пусто), сравнение по `name`+`itemType` |
| 9 | JSON `global.flag` |
| 10 | `global.plot` |
| 11 | JSON `global.entity_state` |
| 12 | JSON статов: `hp`, `maxhp`, `atk`, `def`, `base_atk`, `base_def`, `lv`, `gold`, `name` (`player_name`) `[v3]` |
| 13 | строка `ChatterboxVariablesExport()` `[v3]` |
| 14 | `SAVE_FORMAT_VERSION` |

Подробный разбор построчного формата: [Форматы данных](../architecture/data-formats.md).

## Загрузка: `scr_saveLoad(_change_room = true)`

Читает файл целиком в локальные переменные, валидирует и только потом применяет глобалы: битый сейв не оставляет сессию в полузагруженном состоянии.

**Детект версии** по строке после `entity_state`: начинается с `{` → stats_json формата v3 (затем строка Chatterbox и номер версии); число → v2; EOF → v1. Сейв с `_save_version > SAVE_FORMAT_VERSION` отклоняется с ошибкой в логе: раскладка полей новее текущей неизвестна.

**Миграция v1/v2.** В старых сейвах нет секции статов, поэтому подставляются дефолты `scr_inventory_init` (`stat_hp`/`stat_maxhp` `99`, `base_atk`/`base_def` `0`, `lv` `20`, `gold` `99`, `"CHARA"`).

Для v3 без `base_atk`/`base_def` база выводится вычитанием бонуса экипировки; эффективные `stat_atk`/`stat_def` всегда пересчитывает `scr_stats_recalc()`.

**Chatterbox.** При непустой JSON-строке вызывается `ChatterboxVariablesImport`; при отсутствии данных (v1/v2 или пустая строка) запускаются `ChatterboxVariablesResetAll()` + `ChatterboxVariablesClearVisitedAll()`, чтобы переменные прошлой сессии не утекли в загруженную.

!!! warning "Ошибка ResetAll после выборов (`S07-01`)"
    Если до загрузки в этой сессии игрок проходил диалоговые выборы, `ChatterboxVariablesResetAll()` вызывает `show_error` на константах и на `visited(...)`-ключах с пробелами (например, `RM_002: FOUNTAIN`).

**Применение.** Заполняются `__save_playtime_seconds`, `inventory` (или `scr_inventory_init()` при битой секции), `equipped_weapon`/`equipped_armor` по индексам, `flag`, `plot`, `entity_state`, `stat_*`, `player_name`; координаты уходят в `global.__next_spawn_*`.

**Режим `_change_room = true`** (дефолт) дополнительно сбрасывает runtime-состояние и меняет комнату:

1. Активная катсцена завершается штатно через `finish_cutscene()` менеджера (флаги-сироты снимаются вручную, если менеджер уже мёртв); брошенный сборщик `__cutscene_build_mgr` уничтожается.
2. `global.__interacted_targets` и `global.room_flags` очищаются (сессионное состояние).
3. `obj_player` и `obj_changingRoomsController` уничтожаются, выполняется `room_goto(_room)`.
4. Выставляется `global.__dev_spawn` с координатами сейва; игрока создаёт `obj_globalManager` в новой комнате.

**Режим `_change_room = false`** применяет только глобалы (инвентарь, флаги, статы, spawn-override) без сброса runtime-состояния, уничтожения инстансов и `room_goto`: используется внутренними стресс-тестами.

**Вспомогательные функции** (все в `scr_saveLoad.gml`): `scr_save_slot_names()`: список слотов; `scr_save_metadata_defaults(slot, path)`: дефолтная метаструктура пустого/битого слота; `scr_save_read_metadata(slot_path)`: позиционный парсер «шапки» (`x`, `y`, `facing`, `room`, `playtime`) для кэша и меню.

## Быстрый сейв: `scr_global_quick_save()`

Вызывается по `F7` из `scr_global_debug_hotkeys` (только при включённом `global.debug`). Отказывается, если открыт UI, идёт катсцена (`scr_checkUIBlocking`) или текущая комната входит в `global.is_menu_room`:

- при пустом `current_save_slot` выбирает первый слот списка;
- после `scr_saveSave()` обновляет `last_played_save_slot`, `game_state` (`total_playtime_seconds`) и кэш `__save_slot_metadata_cache`, затем выводит уведомление `"Saved"`.

## Playtime

- **`global.__save_playtime_seconds`**: время текущего сейва, пишется строкой 5 файла слота.
- **`global.__total_playtime_seconds`**: суммарное время через все сессии, персистится в `game_state.dat`.
- Накопление в `obj_globalManager/Step_0`: `delta_time / 1000000` прибавляется к обоим счётчикам, только вне menu-комнат.
- `obj_globalManager/Other_3` (Game End) копирует `__total_playtime_seconds` в `global.game_state.total_playtime_seconds` и пишет `scr_game_state_save`, но пропускает запись при `global.clean_state == true`, чтобы не воскрешать `game_state.dat` после `scr_resetGameToDefault`.
- Форматирование: `scr_format_playtime(seconds)` → строка `H:MM:SS`; используется в меню слотов и в настройках.

## `game_state.dat`

Построчный `key=value` файл (`scr_game_state_load`/`scr_game_state_save`): хранит `last_played_save_slot` и `total_playtime_seconds`. Запись атомарная через `.tmp`, как у сейвов; при чтении значения нормализуются (`true`/`false`, числа). Подробнее: [Форматы данных](../architecture/data-formats.md).

## `entity_state` и мировые флаги в сейве

`global.entity_state` — реестр состояний сущностей с ключами `"room_name:entity_id"` (`scr_entity_state_get/set/clear`), целиком сериализуемый в строку 11 сейва.

- Персистентные комнатные флаги лежат в этом же реестре под зарезервированной сущностью `"_room"` (`scr_world_flag_set`/`scr_world_flag_get`).
- Сессионные `global.room_flags` в сейв не входят и сбрасываются при загрузке и новой игре. См. [Глобальное состояние](../architecture/global-state.md).

## Что сохраняется / что нет

| Данные | В сейве |
|--------|---------|
| Позиция игрока (`x`, `y`, `facing`), комната | да |
| `__save_playtime_seconds` | да |
| Инвентарь + экипировка | да (JSON + индексы) |
| `global.flag`, `global.plot` | да |
| `global.entity_state`, world-флаги (`_room`) | да (JSON) |
| Статы `stat_*`, `player_name` | да (v3; для v1/v2: дефолты) |
| Переменные и visited-метки Chatterbox | да (v3; иначе сброс) |
| `last_played_save_slot`, `total_playtime_seconds` | в `game_state.dat` |
| `global.room_flags`, `__interacted_targets`, состояние катсцен | нет: сессионные, сбрасываются |
| Настройки (`player_settings.dat`) | нет: отдельный файл |

## См. также

- [Форматы данных](../architecture/data-formats.md) — построчный формат сейва и `game_state.dat`
- [Глобальное состояние](../architecture/global-state.md) — `entity_state`, `flag`, `plot`, слоты
- [Инициализация](../architecture/initialization.md) — `obj_Init`, прогрев кэша метаданных
- [Инвентарь и статы](inventory-and-stats.md) — `inventory_serialize`, `scr_stats_recalc`, дефолты `stat_*`
- [Ввод](input.md) — действия `confirm`/`back`/`delete`, ребиндинг
- [UI и меню](ui-and-menus.md) — `scr_ui_read_actions`, `scr_ui_nav_vertical`
- [Отладка и тестирование](debug-and-testing.md) — горячие клавиши `F7`, `DEV-LOAD`

<!-- sources: scripts/scr_saveSave/scr_saveSave.gml; scripts/scr_saveLoad/scr_saveLoad.gml; scripts/scr_global_quick_save/scr_global_quick_save.gml; scripts/scr_game_state/scr_game_state.gml; scripts/scr_format_playtime/scr_format_playtime.gml; scripts/scr_defaultLoad/scr_defaultLoad.gml; scripts/scr_resetGameToDefault/scr_resetGameToDefault.gml; scripts/scr_entity_state/scr_entity_state.gml; scripts/scr_global_debug_hotkeys/scr_global_debug_hotkeys.gml:58-62; scripts/scr_ui_read_actions/scr_ui_read_actions.gml; objects/obj_save/Create_0.gml; objects/obj_save/Step_0.gml; objects/obj_save/obj_save.yy; objects/obj_saveManager/Create_0.gml; objects/obj_saveManager/Step_0.gml; objects/obj_saveManager/Draw_64.gml; objects/obj_globalManager/Step_0.gml:63-70; objects/obj_globalManager/Other_3.gml; objects/obj_Init/Create_0.gml:67-90,213-259; rooms/rm_savesSelect/rm_savesSelect.yy; rooms/rm_road_curve/rm_road_curve.yy; datafiles/Dialogues/fountain.yarn -->


## Heal на сейвпоинте

С версии живого оверворлда `obj_save` является точкой отдыха: успешное взаимодействие маркером один раз восстанавливает `global.stat_hp = global.stat_maxhp` в той же ветке, которая регистрирует взаимодействие и открывает диалог/меню сохранения. Повторного расходования или cooldown нет: heal бесплатный и повторяемый. Логика находится до открытия `obj_saveManager`, поэтому HP восстанавливается даже если игрок закроет меню без записи сейва.
