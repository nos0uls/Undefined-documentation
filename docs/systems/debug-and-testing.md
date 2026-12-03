---
title: Отладка и тестирование
tags:
  - debug
  - testing
  - rooms
  - ui
  - cutscenes
---

# Отладка и тестирование

Встроенные средства разработчика: скрытая активация `global.debug`, горячие клавиши `F1`–`F12`, `~` и `Q`, dev-спавн игрока, режим призрака, прогон скриншотов комнат, внутренний тест-фреймворк катсцен с меню по `~` (Backquote) и debug-панель катсцен по `F10`.

!!! abstract "Кратко"
    - `global.debug` включается F12×5, пунктом настроек или зашитым значением в `obj_Init`.
    - Внутриигровой раннер `obj_cutsceneTest` (~) + CLI `bash tools/run_qa_probes.sh` (группы `probes`, `visual`).
    - Подводный камень: rollback по `R` не чистит `active_emotes` и не отменяет `obj_changingRoomsController`.

## Обзор

- **Флаг** `global.debug`: инициализируется в `obj_Init` из `global.player_settings.debug_enabled`, включается комбинацией `F12` ×5 или пунктом настроек.
- **Диспетчер хоткеев**: `scr_global_debug_hotkeys()`, вызывается каждый Step из `obj_globalManager/Step_0` и сразу выходит при `global.debug == false`. `F8` обрабатывается отдельно: `scr_player_debug_ghost()` в `Step_0` `obj_player`, т.к. мутирует инстанс-поля игрока.
- **Dev-спавн**: канал `global.__dev_spawn` + `__dev_spawn_x/y/facing`; применяет `scr_global_handle_dev_spawn()` (Step `obj_globalManager`).
- **Тесты**: каталог `scr_test_catalog()` + раннер в `obj_cutsceneTest` (меню по `~`/Backquote).

## Активация `global.debug`

`scr_debug_activation_check()` (`obj_globalManager/Step_0`) считает нажатия `vk_f12`: каждое нажатие инкрементирует `global.__debug_activation_count` и заново взводит `global.__debug_activation_timer = 2.0` (секунды, отсчёт по `delta_time`): окно скользящее, достаточно не делать пауз дольше 2 с между нажатиями; при истечении таймера счётчик сбрасывается. Пять нажатий включают `global.debug`. При активации:

1. `global.player_settings.debug_enabled = true` и `scr_saveSettings()`: debug переживает перезапуск.
2. Если открыт `obj_settingsManager`, синхронизируется `local_settings.debug_enabled`, иначе apply из меню откатил бы флаг.
3. Уведомление `"Debug enabled permanently — disable in Settings"` через `global.show_notification`: текст сразу сообщает, что флаг сохранён в настройках и переживает перезапуск.

Второй путь — пункт `debug` в меню настроек (`obj_settingsManager`), переключающий `local_settings.debug_enabled` + `apply_and_save_settings()`. Пункт заблокирован при `global.clean_state == true` («режим тестера» после `scr_resetGameToDefault`), если `global.debug` ещё не включён. Комбинация `F12` `clean_state` не проверяет.

## Горячие клавиши

Все клавиши — `keyboard_check_pressed`, работают только при `global.debug == true` (кроме `F12`).

| Клавиша | Действие | Реализация |
|---------|----------|------------|
| `F12` ×5, паузы < 2 с | Включить `global.debug` | `scr_debug_activation_check` |
| `F1` | Toggle `global.debug_show_info`: оверлей FPS, depth игрока, имя комнаты, позиция | `scr_toggle_debug_flag`, отрисовка в `obj_globalManager/Draw_64` |
| `F2` | Toggle `global.debug_show_colliders`: bbox `obj_collider` (красный) и `par_interactable` (жёлтый) в GUI-координатах | `draw_debug_collider` (`scr_debug_draw_helpers`) |
| `F3` | Toggle `global.debug_show_hitbox`: bbox игрока от текущего спрайта и маркер взаимодействия | `scr_toggle_debug_flag` |
| `F4` | Полный перезапуск игры | `scr_game_restart()` в `scr_global_debug_hotkeys`: сбрасывает `__init_done`, аудио, Chatterbox, уничтожает игрока, менеджеры и меню перед `game_restart()` |
| `F5` | Предыдущая игровая комната | `__debug_jump_room(-1)` |
| `F6` | Следующая игровая комната | `__debug_jump_room(1)` |
| `F7` | Быстрый сейв в текущий слот | `scr_global_quick_save()` (см. [Система сохранений](save-system.md)) |
| `F8` | Toggle режима призрака у игрока | `scr_player_debug_ghost` (Step `obj_player`) |
| `F9` | Toggle `global.debug_show_music`: оверлей музыкального движка | `obj_music_ctrl/Draw_64` |
| `F10` | Debug-панель катсцен (табы, pause/step/slowdown/rollback) | `obj_cutsceneManager` Step/Draw_64, см. [Debug-панель катсцен](#cutscene-debug-panel) |
| `F11` | Принудительный пропуск текущего action активной катсцены | `obj_cutsceneManager.force_skip_current_action()`: cleanup action + сдвиг очереди; ручной watchdog |
| `~` (Backquote, `vk 192`) | Меню тестов катсцен `obj_cutsceneTest` | создаёт инстанс на `scr_layer_ensure_instances()`, если его нет в комнате |
| `Q` | Toggle безрамочного окна (`fullscreen_borderless`) | `scr_global_toggle_fullscreen`: отдельный вызов в `obj_globalManager/Step_0` под `global.debug` |

`F5`/`F6` идут через `scr_get_next_game_room(direction)`, который шагает `room_next`/`room_previous` и пропускает служебные комнаты фильтром `scr_room_is_dev_navigation_excluded` (`global.__service_menu_rooms` + `rm_init` + `SCREENSHOTS`). Перед `room_goto` взводится dev-спавн с `undefined`-координатами: игрок окажется в центре целевой комнаты с `facing = DIR.DOWN`.

Переключить любой флаг вручную: `scr_toggle_debug_flag("debug_show_colliders")`: инвертирует `global[$ flag_name]`, при неизвестном имени пишет warning в лог.

## Dev-спавн и `rm_devLoad`

Канал спавна — четыре глобала (дефолты в `obj_Init`):

- `global.__dev_spawn`: флаг «после следующего `room_goto` спавнить игрока»;
- `global.__dev_spawn_x` / `__dev_spawn_y`: `undefined` означает центр целевой комнаты (`room_width/2`, `room_height/2` считаются уже после перехода);
- `global.__dev_spawn_facing`: направление (`global.DIR.*`); дефолта нет: все писатели выставляют его в том же кадре.

`scr_global_handle_dev_spawn()` в Step `obj_globalManager` срабатывает один раз на флаг:

- если `obj_player` существует, переставляет его (обнуляет `xspd`/`yspd`, фракции, `can_move = true`, ставит спрайт по `scr_sprite_for_facing(facing)`);
- иначе создаёт инстанс на слое `scr_layer_ensure_instances()`.
- Писатели канала: `F5`/`F6`, `obj_devLoader`, `scr_saveLoad` (переносит `__next_spawn_*` из сейва), `scr_defaultLoad` и возврат из теста (`obj_cutsceneTest`).

`rm_devLoad` — комната-меню выбора комнаты для dev-прыжка (`RoomCreationCode` создаёт неперсистентный `obj_devLoader`):

- список берётся из `global.rooms_by_name` (fallback: `room_first`/`room_next`), фильтруется через `scr_room_is_dev_navigation_excluded` и сортируется по имени;
- две колонки, навигация через `scr_ui_read_actions` + `scr_ui_list_controller`; `confirm` взводит dev-спавн (`DIR.UP`) и делает `room_goto`, `back` возвращает в `rm_savesSelect`;
- вход: пункт `DEV-LOAD` внизу списка `obj_saveManager`, видимый только в режиме загрузки при `global.debug`.

## Режим призрака (`F8`)

У игрока два канала: `debug_ghost`: ручной toggle по `F8` (`scr_player_debug_ghost`, Step `obj_player`); `transition_ghost`: принудительное окно антизастревания на 16 кадров после смены комнаты (взводит `scr_global_on_room_change`, снимает `scr_global_transition_safety`). Эффективное значение — `ghost_mode = debug_ghost || transition_ghost`; его читает `scr_player_movement` (пропуск коллизий).

!!! warning "F8 не снимает transition-окно"
    `F8` переключает только `debug_ghost`: пока не истекло 16-кадровое окно `transition_ghost`, `ghost_mode` остаётся включённым: защита от застревания не гасится клавишей.

## Скриншоты комнат: `screenshot` и `SCREENSHOTS`

Комната `SCREENSHOTS` в `RoomCreationCode` создаёт объект `screenshot` (`persistent`, переживает `room_goto`). Это state machine, которая проходит все игровые комнаты и пишет каждую тайлами в `working_directory/screenshots/`:

1. `boot`: очищает папку вывода, собирает очередь комнат обходом `room_first`→`room_next`. Фильтр — `scr_room_is_dev_navigation_excluded` плюс `capture_extra_excluded_rooms` = `rm_cutsceneTest`, `roomForDialogueTesting`, `DevRoom1`.
2. При создании включает `global.cutscene_camera_override` (хранит прежнее значение для отката). В каждой комнате: снимает follow-target с `view_camera[0]` (`camera_set_view_target`), считает сетку, пишет meta, прячет игрока (`image_alpha = 0`), ждёт `room_settle_frames = 8` кадров.
3. Комната режется сеткой `capture_rows × capture_cols` по размеру viewport; на каждый тайл: `camera_set_view_pos`, `camera_settle_frames = 2` кадра, затем `screen_save` в Draw GUI (оверлей в кадр не попадает).
4. Файлы: `room_name-rNNN-cNNN.png` + `room_name-meta.json` (`room_name`, `file_prefix`, `room_width/height`, `capture_width/height`, `rows`, `cols`, `naming`): метаданные для сборки полного изображения комнаты в редакторе.
5. `ESC`: abort. По завершении runner возвращается в `entry_room`; при запуске из `SCREENSHOTS` возврата нет: статус висит 120 кадров, затем инстанс удаляется. Clean Up восстанавливает `cutscene_camera_override`, camera target и состояние игрока.

## Тест-фреймворк катсцен

!!! note "Внутренний инструмент"
    `scr_test_*` — инструментарий разработчика, а не игровая механика: тесты крутятся в живой сессии и мутируют глобальное состояние (для изоляции есть snapshot/restore).

### Компоненты

| Скрипт | Содержимое |
|--------|------------|
| `scr_test_framework` | База: `scr_test_init(name)`, `scr_test_assert(cond, msg)`, `scr_test_assert_true`, `scr_test_assert_eq`, `scr_test_current_failed`, `scr_test_results_clear`, `scr_test_print_summary`, `scr_test_snapshot_state` / `scr_test_restore_state`. Плюс карта статусов `global.__test_status_map` (`scr_test_record_result`, `scr_test_failed_ids`) и авто-проверка утечек инстансов `scr_test_leak_check()` (база — снимок счётчиков в `scr_test_init`) |
| `scr_test_asserts` | Доменные ассерты: позиция/facing/visible/depth/спрайт/переменные актёра, `actor_exists`, `flag`/`plot`, камера (at/centered/tracking/shake), музыка (playing/stopped/paused/volume/pitch/duck/intensity), эмоции, диалог (open/closed/speed/flags/emotion), `mark_node`, fade, произвольный global, очередь interact. Плюс хелперы `scr_test_remember_position`, `scr_test_simulate_action_press`, `scr_test_simulate_interact`, `scr_test_set_global_var`, `scr_test_set_skippable`, `scr_test_rapid_restart`, `scr_test_hold_action` (удержание клавиш действия N кадров — для тестов движения игрока) |
| `scr_test_runner` | Очереди прогона: `scr_test_runner_build_all()`, `scr_test_runner_build_category(category)`, `scr_test_runner_build_group(group)` (мета-вкладка), `scr_test_runner_build_failed()` (только упавшие по `__test_status_map`), `scr_test_runner_start_test(item)`: для `fn`-теста вызывает функцию напрямую, для `json`: `cutscene_load_json` + `start_cutscene`. `scr_test_export_report()` пишет `working_directory/test_reports/latest_run.json` и `latest_run.md` |
| `scr_test_catalog` | `scr_test_catalog()`: массив записей `{ id, label, json|fn, category, desc, expect_fail?, solo? }` (`solo: true` исключает тест из пакетных прогонов — для сценариев со сменой комнаты). Мета-группы меню: `scr_test_groups()`, `scr_test_group_label(group)`, `scr_test_group_for_category(category)` |
| `scr_stress_tests` | GML-стресс-тесты: строят менеджеров катсцен программно из `Action`-структур для ассертов посреди проигрывания |
| `scr_test_player` | Тесты игрока: движение по 4 направлениям и диагонали, стена/скольжение, узкий коридор, анти-туннелирование, склоны и их стыки, interaction-тесты (confirm перед интерактивом, LOCKED-ввод, триггер смены комнаты) |

`scr_test_snapshot_state()` сохраняет в `global.__test_state_snapshot` клоны `flag`, `entity_state`, `inventory`, статов `stat_*`, экипировки, `player_name`, `current_save_slot` и экспорт Chatterbox (`ChatterboxVariablesExport`); `scr_test_restore_state()` возвращает всё обратно, дёргает `scr_stats_recalc()` и удаляет тестовые файлы `save_test_v3.txt`/`save99.txt`.

### Каталог тестов

`scr_test_catalog()` содержит **174 записи**: `157` основных тестов (`155` пакетных в `all` + `2` `solo: true`, меняющих комнату) и `17` QA-зондов (`probe: true`: `13` в группе `probes` + `4` в группе `visual`).

Категории разложены по **9 мета-вкладкам** (`scr_test_groups()`): `all`, `core`, `dialogue`, `flow`, `physics`, `interact`, `system`, `probes`, `visual`. Незнакомые и `stress_*` категории через `scr_test_group_for_category` попадают в `system`.

??? note "Полный каталог по категориям (174 записи)"
    | Категория | Кол-во | Тесты (`id`) |
    |-----------|--------|--------------|
    | `movement` | 15 | `move_basic`, `move_relative`, `move_direct`, `move_collision`, `move_path`, `move_rel_dir`, `jump`, `halt`, `halt_replay`, `set_position`, `set_position_relative`, `move_to_target_offset`, `move_to_target_offset_follow`, `set_position_to_target`, `legacy_movement` |
    | `camera` | 8 | `camera_track`, `camera_pan`, `camera_center`, `camera_shake`, `shake_nonblocking`, `camera_pan_obj`, `camera_pan_speed`, `camera_track_until_stop` |
    | `actors` | 9 | `actor_create`, `spawn_entity`, `flip`, `spin`, `emote`, `set_emotion`, `attach_detach`, `detach_keep_world`, `legacy_actors` |
    | `state` | 21 | `animate`, `set_animation_frame`, `auto_facing`, `auto_walk`, `set_facing`, `set_depth`, `set_depth_auto`, `set_visible`, `set_property`, `tween`, `tween_camera`, `fade_in`, `fade_out`, `shake_object`, `legacy_animation`, `set_flag`, `set_plot`, `checkpoint_restore`, `checkpoint_restore_extreme`, `room_change` (`solo`), `partial_control` |
    | `dialogue` | 16 | `dialogue`, `dialogue_speed`, `portrait_next`, `portrait_now`, `clear_dialogue`, `wait_for_dialogue`, `wait_typing`, `wait_dialogue_cue`, `dialogue_control`, `dialogue_prevent_skip`, `dialogue_skip_typing`, `dialogue_stay_open`, `dialogue_auto_advance`, `mark_node`, `dialogue_chain`, `legacy_dialogue` |
    | `composite` | 14 | `sequence`, `parallel`, `parallel_splice_abort`, `branch_true`, `branch_false`, `guard_global`, `guard_wait_until_true`, `guard_timeout`, `guard_global_var_end`, `guard_node_reached`, `schedule_action`, `wait_for_interact`, `set_instant`, `beat_wait_beat` |
    | `edge` | 6 | `empty_sequence`, `invalid_target`, `missing_json` (`expect_fail`), `rapid_restart`, `skippable_flag`, `zero_wait` |
    | `music` | 13 | `play_music`, `stop_music`, `music_volume`, `music_duck_unduck`, `music_pitch`, `music_pause_resume`, `play_boss_music`, `crossfade_music`, `music_intro_loop`, `music_intro_layered`, `boss_music_phase`, `play_sfx`, `restore_previous_music` |
    | `stress_saveload` | 12 | `stress_save_shake`, `stress_save_move`, `stress_save_globals`, `stress_restore_missing`, `stress_multi_cp`, `stress_cleanup_trans`, `stress_save_v3_cycle`, `stress_branch_flag`, `stress_save_load_basic`, `stress_entity_state`, `stress_save_dialogue`, `stress_room_transition` (`solo`) |
    | `stress_interact` | 9 | `stress_par_4way`, `stress_wfi_abort`, `stress_wfi_timeout`, `stress_nested_par`, `stress_sched_block`, `stress_branch_par`, `stress_attach_move`, `stress_goto_guard`, `stress_partial_control` |
    | `stress_params` | 9 | `stress_instant_all`, `stress_move_zero_spd`, `stress_move_neg_coords`, `stress_move_large_coords`, `stress_wait_zero`, `stress_tween_zero`, `stress_shake_zero_mag`, `stress_spin_zero_spd`, `stress_lerp_factor` |
    | `stress_lifecycle` | 6 | `stress_rapid_restart`, `stress_abort_mid`, `stress_instant_toggle`, `stress_create_destroy`, `stress_finish_cleanup`, `stress_mass_actors` |
    | `stress_skip` | 3 | `stress_skip_back`, `stress_prevent_skip`, `stress_skip_spam` |
    | `player_physics` | 8 | `player_move_4dir`, `player_move_diag`, `player_wall_block`, `player_wall_slide`, `player_narrow_gap`, `player_tunneling`, `player_slope_climb`, `player_slope_junction` |
    | `player_interact` | 3 | `player_interact_confirm`, `player_input_lock`, `player_room_trigger` |
    | `watchdog` | 2 | `watchdog_warning`, `watchdog_force_skip` |
    | `leaks` | 1 | `leaks_cleanup` |
    | `stress_dialogue` | 1 | `stress_dialogue_nonblocking` |
    | `stress_gameplay` | 1 | `stress_inventory_stats` |
    | `probe` | 13 | `probe_s07_01_resetall`, `probe_rt01_emote_rollback`, `probe_x2_03_named_wait`, `probe_x2_04_room_rollback`, `probe_s01_02_zombies`, `probe_s09_01_p3r_back`, `probe_s06_06_ternary`, `probe_e1s03_02_nan`, `probe_s02_03_typed_ref`, `probe_e2a_04_asset`, `probe_e1s07_02_pmap`, `probe_s03_01_is_method`, `probe_misc_runtime` |
    | `visual_probe` | 4 | `visual_01_camera_rooms`, `visual_02_emote_rollback`, `visual_03_settings_draw`, `visual_04_saves_select` |

JSON-тесты лежат в `datafiles/cutscenes/tests/` (стресс-кейсы: `tests/stress/`); ассерты внутри JSON вызываются действием `run_function` с именем `scr_test_assert_*`.

## `obj_cutsceneTest`: меню тестов (`~`)

Инстанс размещён в `rm_cutsceneTest` и `DevRoom1` (`confirm` в радиусе `interact_radius = 50`), а в любой комнате открывается/создаётся по `~` (`vk 192`). Пока меню открыто, `obj_player.can_move = false`, а хоткей `Q` переключает вкладку назад вместо fullscreen.

- **Навигация (`scr_ui_read_actions`)**: `↑`/`↓` скролл, `confirm` запуск, `back`/`ESC` закрытие, `←`/`→` или `Q`/`E` (`LB`/`RB`) смена вкладки, `TAB` (`gp_select`) фильтр «только упавшие».
- **UI и шрифты**: сверху пункты `>> Run Failed Only (N)` и `>> Run <группа> Tests`, бейджи `v`/`x`/`-` из `global.__test_status_map`, внизу карточка инспектора; текст строго ASCII: статусы используют `v`/`x`/`-` вместо отсутствующих в menu-шрифтах `✔`/`✖`.

**Одиночный запуск**: `scr_test_results_clear()` → `scr_test_snapshot_state()` → `global.__cutscene_test_return` → `scr_test_init(item.id)` → JSON или `fn`. После `!global.cutscene_active`: restore состояния и возврат игрока на точку.

**Пакетный режим (Run All / Run Failed)**:

- Строится очередь `scr_test_runner_build_group()` / `build_failed()` (`obj_cutsceneTest` — `persistent: true`, но `solo: true` и `probe: true` исключаются из пакетного `all`, чтобы переходы между комнатами и спец-зонды не нарушали изоляцию).
- На границе каждого теста результат пишется в `__test_status_map`, проверяется `scr_test_leak_check()`; watchdog на `60 * fps` кадров делает `finish_cutscene()` при зависании; `expect_fail: true` инвертирует итог.
- По завершении: `scr_test_print_summary()`, экспорт `working_directory/test_reports/latest_run.{json,md}`, toast и `game_end(code)` через ~4 секунды (`menu_exit_timer`); `back` во время прогона даёт досрочный abort с частичным отчётом.

**Симуляция ввода**: стресс-тесты ставят клавиши в `__inject_key_queue` (жмутся 4 кадра в начале Step `obj_cutsceneTest`); `__inject_self_guard` глушит собственные обработчики `back` во время `scr_test_simulate_action_press`, чтобы нажатие не сорвало Run All.

## CLI-прогон QA (`tools/run_qa_probes.sh`)

Headless-пайплайн проверки скрытых багов и визуальных регрессий: `bash tools/run_qa_probes.sh` запускает `tools/run_cutscene_tests.sh` для групп `probes` и `visual`, а затем передаёт логи в `tools/qa_report.py`, который формирует отчёт `build_test_cli/qa_report/QA_PROBES_REPORT.md` и собирает PNG-скриншоты (`qa_snapshots/`).

```mermaid
flowchart LR
    SH["tools/run_qa_probes.sh"] --> RCT["tools/run_cutscene_tests.sh"]
    RCT --> Igor["Igor: Linux Compile (BUILD_DIR)"]
    Igor --> Run["./runner -cutscene-test под xvfb-run"]
    Run --> PR["группа probes: 13/13 зондов"]
    Run --> VI["группа visual: 4/4 прогона, 6/6 PNG"]
    PR --> Rep["tools/qa_report.py → QA_PROBES_REPORT.md (19 вердиктов)"]
    VI --> Rep
```

- **Группы**: `probes` проверяет 13 функциональных зондов движка (`S07-01`, `RT-01`, `X2-03`, `X2-04`, `S09-01` и др.); `visual` делает 4 визуальных прогона с захватом 6 чистых PNG без runner HUD (`depth = -10001`).
- **Вердикты**: `QA_PROBES_REPORT.md` группирует строки `[QA VERDICT]` с метками `BUG_CONFIRMED`, `OK`, `BEHAVIOR`.
- **Логи попыток**: `run_cutscene_tests.sh` сохраняет раздельный лог `test_run_<group>_attempt<N>.log` (диагностика ретраев без потери упавших прогонов), очищает `BUILD_DIR/game` перед запуском, а при `CLEAN_CACHE=1` — и `BUILD_DIR/cache`.

## Debug-панель катсцен (`F10`) { #cutscene-debug-panel }

`obj_cutsceneManager` отрисовывает расширенную debug-панель поверх базового оверлея (`debug_enabled` + `cutscene_engine_settings.json → debug.show_overlay`). Панель открывается/закрывается по `F10` при активной катсцене.

| Клавиша | Действие |
|---------|----------|
| `Tab`, `[`, `]` | Вкладки: Timeline / Actors / Wait+Cond |
| `P` | Пауза / продолжить катсцену (флаг `debug_paused`) |
| `O` | Один кадр на паузе — epoch-механизм `debug_step_epoch`: нажатие инкрементирует эпоху, каждый исполнитель (менеджер, актёры, runtime-эффекты) делает ровно один шаг на эпоху независимо от порядка Step |
| `-` / `=` | Скорость времени: `0.25×` / `0.5×` / `1×` / `2×` / `4×` (накопитель вместо лишних тиков при <1× и повторные тики при >1×) |
| `R` | Rollback к предыдущему action |
| `F11` | Принудительный пропуск текущего action (`force_skip_current_action`) |
| `F12` | Скрыть/показать оверлей панели (debug остаётся активным) |

**Rollback.** На каждый старт action панель снимает полный snapshot (`__cutscene_create_snapshot` — та же machinery, что у `checkpoint_state`, лимит `debug_rollback_max = 30`):

- Нажатие `R` вызывает общий `__cutscene_apply_snapshot` (тот же путь, что у `restore_state`): runtime-cleanup → откат shake-офсетов → чистка transient-актёров → актёры → игрок → камера → музыка → глобалы → инстансы → состояние менеджера → индекс очереди.
- Ограничение: snapshot внутри `ActionParallel` откатывает в точку до parallel — ветка переигрывается целиком (warning в лог).

**Fail-marker.** При зависании (watchdog `debug_stuck_warning_frames = 600`) или явном фейле позиция пишется в `working_directory/cutscene_debug_fail.json`; при следующем открытии панель подсвечивает «в прошлый раз упало здесь».

## CLI-прогон: `tools/run_cutscene_tests.sh`

Харнесс для прогона каталога без IDE: компилирует проект через Igor (`Linux Compile`, VM), распаковывает `Undefinedtale888.zip` + `runner.zip` и запускает `./runner -cutscene-test [группа]`. При старте `obj_Init` читает `parameter_string`, включает `global.__cutscene_test_autorun` и переводит игру в `rm_cutsceneTest`.

```bash
# Полный прогон (все группы каталога, кроме solo и probes/visual)
tools/run_cutscene_tests.sh

# Только одна-две группы
TEST_GROUPS="core dialogue" tools/run_cutscene_tests.sh

# Переменные: TEST_TIMEOUT (def 900), TEST_RETRIES (def 1), BUILD_DIR, GM_RUNTIME
```

- **Группы**: вкладки `scr_test_groups()`: `all`, `core`, `dialogue`, `flow`, `physics`, `interact`, `system`, `probes`, `visual`. Батчинг по процессам защищает от сегфолтов VM-раннера под Linux (`libc.so.6`).
- **Коды выхода**: `0` — все тесты зелёные; `1` — есть провалы; `2` — ошибка сборки или незавершённый краш после ретраев. Без `DISPLAY`/`WAYLAND_DISPLAY` используется `xvfb-run -a`.
- **Детали сборки**: `--of` в Igor обязателен (без него пакет уходит в `output/`); кэш ассетов переиспользуется между прогонами (сброс `CLEAN_CACHE=1`). На NTFS/FUSE холодный прогон по ~1400 файлам работает ощутимо медленнее, чем на нативной ФС/tmpfs.

## Как добавить свой тест

1. JSON-тест: положите файл в `datafiles/cutscenes/tests/` и добавьте запись в массив `scr_test_catalog()`:

```gml title="scripts/scr_test_catalog/scr_test_catalog.gml"
{ id: "my_test", label: "My test", json: "cutscenes/tests/my_test.json",
  category: "movement", desc: "Что проверяет" },
```

2. GML-стресс-тест: напишите функцию `my_stress_fn()` в `scr_stress_tests.gml` (создаёт менеджер, возвращает его) и зарегистрируйте через `fn` вместо `json`:

```gml
{ id: "stress_my", label: "Stress: My case", fn: my_stress_fn,
  category: "stress_lifecycle", desc: "Описание кейса" },
```

`scr_test_init` внутри `fn` вызывать не нужно: оба входных пути (Run All и одиночный запуск) уже инициализируют тест по `id` каталога. Провалы пишите через `scr_test_assert*`; если тест обязан упасть: `expect_fail: true`.

## См. также

- [Система сохранений](save-system.md) — `F7` quicksave, `__next_spawn_*` из сейва
- [Игрок](player.md) — `ghost_mode`, `can_move`, `facing_direction`
- [Ввод](input.md) — `scr_input_pressed`, `scr_ui_read_actions`
- [Комнаты](../architecture/rooms.md) — `rm_devLoad`, `SCREENSHOTS`, room order
- [Инициализация](../architecture/initialization.md) — `obj_Init`, дефолты debug-глобалов
- [JSON-формат катсцен](../cutscenes/json-actions.md) — `run_function`, действия тестов
- [UI и меню](ui-and-menus.md) — пункт `DEV-LOAD` в меню слотов

<!-- sources: scripts/scr_debug_activation_check/scr_debug_activation_check.gml; scripts/scr_toggle_debug_flag/scr_toggle_debug_flag.gml; scripts/scr_global_debug_hotkeys/scr_global_debug_hotkeys.gml; scripts/scr_player_debug_ghost/scr_player_debug_ghost.gml; scripts/scr_global_handle_dev_spawn/scr_global_handle_dev_spawn.gml; scripts/scr_get_next_game_room/scr_get_next_game_room.gml; scripts/scr_global_quick_save/scr_global_quick_save.gml; scripts/scr_debug_draw_helpers/scr_debug_draw_helpers.gml; scripts/scr_global_transition_safety/scr_global_transition_safety.gml:1-30; scripts/scr_global_toggle_fullscreen/scr_global_toggle_fullscreen.gml; scripts/scr_global_on_room_change/scr_global_on_room_change.gml:60-78; scripts/scr_test_framework/scr_test_framework.gml; scripts/scr_test_asserts/scr_test_asserts.gml; scripts/scr_test_runner/scr_test_runner.gml; scripts/scr_test_catalog/scr_test_catalog.gml; scripts/scr_test_probes/scr_test_probes.gml; scripts/scr_stress_tests/scr_stress_tests.gml:1-11; tools/run_qa_probes.sh; tools/run_cutscene_tests.sh; tools/qa_report.py; objects/obj_globalManager/Step_0.gml:30-45; objects/obj_globalManager/Draw_64.gml:62-101; objects/obj_devLoader/Create_0.gml; objects/obj_devLoader/Step_0.gml; objects/obj_devLoader/Draw_64.gml; objects/screenshot/Create_0.gml; objects/screenshot/Step_0.gml; objects/screenshot/Draw_64.gml; objects/screenshot/CleanUp_0.gml; objects/screenshot/screenshot.yy; objects/obj_cutsceneTest/Create_0.gml; objects/obj_cutsceneTest/Step_0.gml; objects/obj_cutsceneTest/Draw_0.gml; objects/obj_cutsceneTest/Draw_64.gml; fonts/ft_inGameFont/ft_inGameFont.yy; fonts/ft_menuFont_small/ft_menuFont_small.yy; objects/obj_Init/Create_0.gml:39-143,176-209; objects/obj_saveManager/Step_0.gml:155-157; objects/obj_settingsManager/Create_0.gml:135-143; objects/obj_music_ctrl/Draw_64.gml:1-4; objects/obj_player/Create_0.gml:242-251; rooms/rm_devLoad/RoomCreationCode.gml; rooms/SCREENSHOTS/RoomCreationCode.gml; datafiles/cutscenes/tests/move_basic.json -->


## Пробы живого оверворлда

Каталог дополнен тремя проверками Этапа 2:

- `party_caterpillar_follow` (`player_physics`) — follower повторяет траекторию игрока с задержкой, доступен resolver'у по `party_key` и удаляется без leak;
- `overworld_reactive_systems` (`player_interact`) — правила `scr_npc_pick_dialogue`, dialogue-режим `obj_cutsceneTrigger` и heal `obj_save`;
- `visual_09_party_chain` (`visual_probe`) — PNG `visual_09_party_chain` с двумя спутниками в `rm_playground` и проверкой `depth == -y`.

Для теста caterpillar раннер временно снимает `global.cutscene_active` на участке свободного движения: сам тест выполняется внутри менеджера катсцен, а продовое follow-движение в активной катсцене намеренно поставлено на паузу.

## Временный P3R menu interact

`obj_p3r_interactable` — временный dev-объект для проверки P3R-меню из оверворлда без клавиш `K`/`L`. Он использует спрайт save-точки, наследует `par_interactable` и открывает основное `obj_p3r_title` при `confirm` маркером игрока. Object property `menu_mode` может быть переключено на `"pause"` в IDE, если нужно тестировать pause/inventory menu тем же интерактом.

Тестовый инстанс `inst_9F41A7C2` стоит в `DevRoom1` на `(320, 170)`. Объект не является продовой точкой входа меню и не должен копироваться в игровые комнаты без отдельного UX-решения.

