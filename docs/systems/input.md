---
title: Ввод (Input)
tags:
  - input
  - gamepad
  - settings
  - controls
---

# Ввод (Input)

Единый API ввода (`scr_inputApi`) отделяет физические клавиши от игровых действий: код опрашивает имена действий (`"confirm"`, `"run"`), а привязку к клавишам клавиатуры и кнопкам геймпада разрешает слой ввода.

!!! abstract "Кратко"
    - 9 действий × 2 слота (клавиатура + геймпад) в `global.input_map`, API `scr_input_down`/`pressed`/`repeater`.
    - Геймпад: слоты `0..3`, крестовина + левый стик с порогом `±0.5`, фронты через `scr_input_gamepad_update`.
    - Подводный камень: блокировка двухуровневая — UI (`scr_checkUIBlocking`) и катсцена (`partial_control` + виртуальный ввод).

## Действия и слоты биндов

`scr_input_actions_list()` возвращает единый список из 9 переназначаемых действий. Его читают UI ребинда, сброс биндов (`scr_resetInputToDefault`) и построение карты ввода (`scr_buildInputMap`):

```gml title="scripts/scr_inputApi/scr_inputApi.gml"
return ["up","down","left","right","run","confirm","back","menu","delete"];
```

Привязки хранятся в `global.player_settings` в виде двух слотов на действие: `input_<action>1` (клавиатура) и `input_<action>2` (геймпад), `-1` = пустой слот (только для слота 2).

`scr_buildInputMap(settings)` собирает `global.input_map` (`действие → [слот1, слот2]`) и прогоняет коды через `scr_input_normalize_key`, отсеивая невалидные значения из повреждённого файла настроек.

Контракт `input_map`: слот 1 — vk-код клавиатуры (целые `2..255`), слот 2 — код кнопки геймпада (`gp_face1`..`gp_padr`, т.е. `32769..32784`); клавиатурный код в слоте 2 и gp-код в слоте 1 нормализуются в `-1`.

### Дефолтные бинды { #defaults }

| Действие | Слот 1 (клавиатура) | Слот 2 (геймпад) | Где используется |
|----------|---------------------|------------------|------------------|
| `up` | `vk_up` | `gp_padu` + стик вверх | Движение (`scr_player_movement`), навигация меню |
| `down` | `vk_down` | `gp_padd` + стик вниз | Движение, навигация меню |
| `left` | `vk_left` | `gp_padl` + стик влево | Движение, навигация меню |
| `right` | `vk_right` | `gp_padr` + стик вправо | Движение, навигация меню |
| `run` | `vk_shift` | `gp_face3` (X / Square) | Модификатор скорости в `scr_player_movement` |
| `confirm` | `ord("Z")` | `gp_face1` (A / Cross) | Взаимодействие (`scr_interaction`), продвижение диалога, подтверждение в меню |
| `back` | `ord("X")` | `gp_face2` (B / Circle) | Отмена в меню, пропуск катсцены (`obj_cutsceneManager`) |
| `menu` | `ord("C")` | `gp_face4` (Y / Triangle) | Открытие/закрытие in-game меню (`scr_callMenuInit`) |
| `delete` | `ord("B")` | `gp_select` | Удаление слота сохранения (`obj_saveManager`) |

### Жёсткие алиасы { #aliases }

Три системных соответствия зашиты в слой ввода поверх биндов: они срабатывают только в UI-контексте (объекты из `scr_ui_objects_list()`), не отображаются в меню ребинда и не могут быть целью или жертвой переназначения:

| Физический ввод | Алиас действия | Мотив |
|-----------------|----------------|-------|
| `vk_enter` (Enter) | `confirm` | Enter интуитивно «подтвердить» в любом меню |
| `vk_escape` (Esc) | `back` | Esc интуитивно «отмена/назад»; также всегда отменяет режим ребинда |
| `gp_start` (Start/Options) | `menu` | Стандартная кнопка меню на всех геймпадах |

Стрелки в меню — отдельный механизм: навигация читает и пользовательские бинды направлений, и стрелки напрямую (стрелки — системные клавиши UI; в геймплее направления идут только через бинды).

При загрузке настроек применяется миграция: Enter/Esc и клавиатурные коды, записанные в геймпад-слот старыми версиями, сбрасываются в `-1` или дефолт.

## Инициализация

`obj_Init/Create_0.gml` готовит глобалы ввода после `scr_loadSettings`/`scr_applySettings`:

- `global.input_map = scr_buildInputMap(global.player_settings)`, `global.input_repeater_defaults` и `__input_repeat_state`;
- `global.__gamepad_axis_prev` / `__gamepad_axis_pressed` и кэш UI-блокировки.

База дефолтов `global.default_settings` создаётся на уровне скрипта `scr_settingsManager.gml` ещё до `obj_Init`.

## API опроса

Три функции покрывают все режимы чтения ввода. Все принимают имя действия и сами проверяют блокировку катсценой.

```mermaid
flowchart LR
    KB["keyboard_* + gamepad_*"] --> Map["global.input_map: действие → слоты 1/2"]
    Map --> Down["scr_input_down (удержание)"]
    Map --> Press["scr_input_pressed (один кадр)"]
    Map --> Rep["scr_input_repeater (повтор 200/120 мс)"]
    Down --> Gate{"cutscene_active?"}
    Press --> Gate
    Rep --> Gate
    Gate -->|"partial_control фильтр"| Virt["__cutscene_virtual_* → false"]
    Gate -->|"свободно"| Game["obj_player / меню / scr_interaction"]
```

| Функция | Сигнатура | Поведение |
|---------|-----------|-----------|
| `scr_input_down` | `(action)` | `true`, пока клавиша или кнопка действия удерживается (`keyboard_check` + геймпад) |
| `scr_input_pressed` | `(action)` | `true` ровно один кадр при нажатии (`keyboard_check_pressed` + геймпад) |
| `scr_input_repeater` | `(action, delay = undefined, interval = undefined)` | Автоповтор нажатия при удержании (для навигации по спискам меню) |

### `scr_input_repeater`

Логика как у повторения печатаемого символа:

1. Первое нажатие → `true` сразу, запускается таймер `delay`.
2. Удержание дольше `delay` → фаза частого повтора: `true` каждые `interval` миллисекунд.
3. Отпускание → сброс состояния.

Дефолты берутся из `global.input_repeater_defaults` (`{ delay: 200, interval: 120 }` мс, задаётся в `obj_Init/Create_0.gml`), время считается по `current_time`. Состояние хранится в `global.__input_repeat_state` на пару «инстанс + действие», так что два одновременно живых UI не делят общий таймер.

### Прочие функции `scr_inputApi`

| Функция | Назначение |
|---------|------------|
| `scr_input__keys_for_action(action)` | Массив назначенных клавиш из `global.input_map` (или `[]`) |
| `scr_input_normalize_key(code)` | Нормализация кода: допустимы `-1` и целые `2..255`; `vk_lshift`/`vk_rshift` сводятся к `vk_shift`, всё остальное мусорное → `-1` |
| `scr_input_rebind(action, new_key)` | Обёртка над `scr_input_rebind_slot` для слота 1 |
| `scr_input_rebind_slot(action, slotIndex, new_key, target_settings)` | Переназначение конкретного слота (см. [Ребинд](#rebind)) |
| `scr_input_keys_hint(settings, action)` | Человекочитаемая подсказка биндов вида `"Z/Enter"` для UI |
| `scr_ui_read_actions(exclude_self)` | Вне `scr_inputApi`: единое чтение ввода для меню: возвращает struct `{up, down, left, right, confirm, back, menu, delete, ui_blocking}`; навигация идёт через `scr_input_repeater`, `back`/`menu` читаются даже при UI-блокировке |

## Геймпад { #gamepad }

Бинды слота 2 хранятся в `input_map` как коды `gp_*` и читаются в `scr_input__gamepad_down`/`scr_input__gamepad_pressed` — геймпад-часть карты проходит тот же путь, что и клавиатурная. Опрос идёт по слотам `0..3` (`gamepad_is_connected`): учитываются все подключённые геймпады, срабатывает первый по порядку слота, сообщивший ввод.

- Кнопки по дефолту: `gp_face1` → `confirm`, `gp_face2` → `back`, `gp_face3` → `run`, `gp_face4` → `menu`, `gp_select` → `delete`, крестовина `gp_padu`/`gp_padd`/`gp_padl`/`gp_padr` → направления; `gp_start` → `menu` (жёсткий алиас, см. [Жёсткие алиасы](#aliases)). Жёсткий алиас `run` на `gp_face2` убран: он конфликтовал с дефолтным `back` на той же кнопке.
- Левый стик: оси `gp_axislv`/`gp_axislh` с порогом `±0.5` тоже дают `up`/`down`/`left`/`right`; для `scr_input_down` стик опрашивается напрямую каждый кадр.
- `pressed` для стика: одно нажатие `gamepad_button_check_pressed` не работает для осей, поэтому `scr_input_gamepad_update()` (вызывается раз в кадр из `obj_globalManager/Step_0`) считает фронты отклонения стика и складывает их в `global.__gamepad_axis_pressed` / `global.__gamepad_axis_prev`.

## Ребинд { #rebind }

Ребинд выполняется в меню настроек: `scr_settings_step_rebind(actions)` вызывается из `Step_0` `obj_settingsManager` (ветка `SETTINGS_STATE.REBIND`) со `self` = его инстанс, читает/пишет `settings_state`, `rebind_action`, `rebind_slot`, `input_delay_timer`, `local_settings`.

Захват клавиши: при `keyboard_check_pressed(vk_anykey)` пойманная клавиша берётся из `keyboard_lastkey`; затем `scr_input_rebind_slot(rebind_action, rebind_slot, caught, local_settings)` пишет её в слот, после чего `scr_settings_apply_and_save` применяет и сохраняет настройки, а состояние репитера действия сбрасывается.

Специальные случаи:

- `vk_escape`: отмена ребинда без записи — для любого действия (Esc — жёсткий алиас `back`). Действие `back` на нажатом слоте тоже отменяет ребинд; для слота 2 это единственный способ выйти без клавиатуры.
- `vk_backspace`/`vk_delete`: очистка слота. Слот 1 очищать запрещено («can't clear primary key!»), слот 2 можно очистить в `-1` (отображается как `-`).
- Запрещённые клавиши слота 1: `vk_enter`, `vk_escape` (жёсткие алиасы) и `vk_f1`–`vk_f12` всегда; Shift (`vk_shift`/`vk_lshift`/`vk_rshift`) для всех действий, кроме `run` (бег должен уметь вернуться на Shift).
- Запрещённые кнопки слота 2: `gp_start` (жёсткий алиас `menu`). Клавиатурные коды в слоте 2 отклоняются с подсказкой — слот принимает только кнопки геймпада.
- `vk_lshift`/`vk_rshift`, пойманные для `run`, нормализуются в общий `vk_shift`, иначе бинд «сужался» бы до одной стороны клавиши.

`scr_input_rebind_slot(action, slotIndex, new_key, target_settings = undefined)`:

1. Валидирует слот (`1` или `2`) и тип кода под слот: слот 1 — только клавиатурные `2..255`, слот 2 — только коды кнопок геймпада `32769..32784` (`gp_face1`..`gp_padr`); `new_key == -1` разрешён только для слота 2. Зарезервированные коды (`vk_enter`, `vk_escape`, `gp_start`) отклоняются для любого слота — это жёсткие алиасы.
2. Сканирует все слоты всех 9 действий на коллизии. Забрать клавишу, которая является дефолтной для своего слота (по `global.default_settings`), нельзя: отказ с нотификацией «can't bind to an already binded key!».
3. Коллизионные слоты освобождаются: в них возвращается дефолт, а если дефолт уже занят другим слотом, то `-1`.
4. Пишет `new_key` в целевой слот. При `target_settings == undefined` (работа с `global.player_settings`) пересобирает `global.input_map` и сохраняет настройки через `scr_saveSettings`.

## Блокировка ввода

Два независимых механизма:

- **UI-блокировка** (`scr_checkUIBlocking(exclude_self, include_cutscene)`):
  - `true`, если открыт объект из `scr_ui_objects_list()` (`obj_settingsManager`, `obj_menu`, `obj_saveManager`, `obj_inGameMenu`, `textboxTest_scribble`, p3r-меню и `obj_sound_test.is_open`) или активна катсцена;
  - кэшируется в пределах кадра через dirty-флаги `obj_globalManager` (`exclude_self` кэш обходит);
  - инстансы с `non_blocking = true` пропускаются.
- **Блокировка катсценой** (`scr_input__is_cutscene_blocked_here(action)`):
  - при `global.cutscene_active` не-UI объекты получают виртуальный ввод (`false`), а UI-объекты (+ `obj_cutsceneManager`, `obj_sound_test`) читают реальный;
  - при `FREE` ввод открыт, при `WHITELIST` работают действия из `partial_control_allowed_actions` (`"move"`, `"interact"`), пустой список оставляет только `confirm`.

Подробнее о режимах частичного контроля: [Partial Control](../cutscenes/partial-control.md).

## Пример

```gml title="objects/obj_menu/Step_0.gml — навигация по меню"
var actions = scr_ui_read_actions(true);
var nav = scr_ui_nav_vertical(select_index, array_length(menuOptions), false, actions);
select_index = nav.index;
if (nav.moved) scr_SFXPlay("move");
if (actions.confirm) {
    scr_SFXPlay("confirm");
    menuOptions[select_index][1]();
}
```

```gml title="scripts/scr_player_movement/scr_player_movement.gml — движение и бег"
var up_key    = scr_input_down("up");
var down_key  = scr_input_down("down");
var left_key  = scr_input_down("left");
var right_key = scr_input_down("right");
current_spd = scr_input_down("run") ? run_spd : walk_spd;
```

!!! warning "Не проверено"
    Порог стика `±0.5` и маппинг `gp_*` проверены по `scr_inputApi.gml`; поведение на конкретных моделях геймпадов (раскладки, мёртвые зоны драйвера) тестами не покрыто.

## См. также

- [Partial Control](../cutscenes/partial-control.md) — режимы `LOCKED`/`WHITELIST`/`FREE` и whitelist действий в катсценах

<!-- sources: scripts/scr_inputApi/scr_inputApi.gml:1-588; scripts/scr_settings_step_rebind/scr_settings_step_rebind.gml:1-106; scripts/scr_checkUIBlocking/scr_checkUIBlocking.gml:1-107; scripts/scr_ui_read_actions/scr_ui_read_actions.gml:1-36; scripts/scr_settingsManager/scr_settingsManager.gml:11-48,404-456; scripts/scr_key_to_string/scr_key_to_string.gml:7; objects/obj_Init/Create_0.gml:85-100,168-174; objects/obj_globalManager/Step_0.gml:14-18; objects/obj_settingsManager/Create_0.gml:62; objects/obj_settingsManager/Step_0.gml:44; objects/obj_saveManager/Step_0.gml:161; objects/obj_cutsceneManager/Step_0.gml:7; objects/obj_menu/Step_0.gml:2-16; scripts/scr_player_movement/scr_player_movement.gml:53-64; scripts/scr_callMenuInit/scr_callMenuInit.gml:7; _meta/input_actions.txt -->
