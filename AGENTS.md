# AGENTS.md — проект «Фабрика» (1С:EDT)

Проект 1С:Предприятие 8.3 в формате **EDT**, разработка на **Linux**, сборка/тесты — на **удалённой Windows-машине** через v8-runner.

## Модель «всё в копию» (высший приоритет)

- **Рабочая база** `Fabrika` (кластер `16X-1CBUH02`) — прод. Агенту **недоступна**: её нет ни в одном конфиге v8-runner. Все действия с ней выполняет Дмитрий вручную.
- **Dev-база** `docker_fabrica` (`Srvr="10.10.234.102";Ref="docker_fabrica"`) — единственная цель сборки, проверок и запусков агента (подключение — в `v8project.local.yaml`).
- Git-модель: `main` ↔ рабочая база (прод); `dev` ↔ dev-база (линия разработки); change-ветки `<область>/<change>` (например `forms/priemka-transport`) — от `dev`.
- Агент коммитит в change-ветки и `dev`. **Merge в `main` — только по явной команде Дмитрия.**
- Релиз — **форма A** (автоматизированный): merge `dev`→`main` по команде → агент запускает релиз-скрипт по ssh (процедура — раздел «Релиз в прод»). До появления скрипта — временно вручную по той же процедуре. `v8-runner make`/`load` для `format=EDT` недоступны — загрузку в прод делает Designer batch.

## Структура проекта

- `fabrika/` — основная конфигурация (EDT-проект, `src/`)
- `fabrika.Основное/`, `fabrika.БОНД_Коннектор/` — расширения (EDT-проекты)
- `openspec/` — спецификации OpenSpec (`changes/` + `specs/`; root = корень репо)
- `.opencode/skills/` — навыки (Широков cc-1c-skills + v8-runner + openspec-*); `.opencode/commands/` — slash-команды `opsx-*`
- `v8project.yaml` — конфиг v8-runner (в корне); `v8project.local.yaml` — machine-local overlay (не в git: подключение к docker_fabrica, пути платформы/EDT CLI, MCP `0.0.0.0:3000`)
- `logs/`, `hash-storages/`, `edt-workspace/`, `designer/`, `temp/`, `convert/` — runtime-состояние v8-runner (gitignored; workPath = корень репо)

## Формат исходников: EDT (важно!)

Исходники — в формате 1C:EDT. Навыки Широкова работают с **Designer XML**. Формы EDT — `Form.form`, объекты — `.mdo`. Не путать: `XmlObject.xml` / `Form.xml` — это Designer-формат (появится после convert).

## Окружение Linux

- **Python для навыков:** `/home/user001/.venvs/1c-skills/bin/python` (3.12, lxml+Pillow+psutil). Все `python ...` вызовы из навыков — только через этот интерпретатор. Системный python3 — 3.6, его не использовать.
- Внутренние сети без прокси: curl к внутренним хостам — `curl --noproxy '*' ...` (env HTTP_PROXY установлен глобально).
- CIFS-шара `/mnt/edt` — не для symlink и не для venv/ИБ (медленно, `nounix`).
- git по SMB: `safe.directory` для репо уже настроен.

## Сборка v8-runner: правила, выведенные тестовым прогоном (2026-12-09/11)

- **`v8project.local.yaml`** (machine-local, не в git; шаблон — `v8project.local.example.yaml`):
  - `infobase.connection` — **БЕЗ кавычек внутри**: `'Srvr=10.10.234.102;Ref=docker_fabrica'`. v8-runner при передаче в cmdline искажает `"` (типографские «ёлочки»), 1cv8 не распознаёт `Srvr` → «Сервер 1С:Предприятия не обнаружен» с адресами самого win1c:1542;
  - `infobase.user` + `password` — **обязательны** (batch-DESIGNER требует аутентификацию ИБ);
  - `tools.edt_cli.path` — абсолютный путь к `1cedtcli.exe` (по строке версии v8-runner установку не находит; на win1c есть EDT 2024.1 и 2025.1, рабочий — 2025.1);
  - `tools.platform.version: '8.3.27.2074'` — версия кластера.
- **`v8-runner init`** (разовый) выполнен 2026-12-09: `edt-workspace/` инициализирован, 3 проекта импортированы. Повторять при пересоздании workspace (первый прогон может упасть на плавающем таймауте импорта — повторить).
- **Порядок проверок**: `check_syntax_edt` — только **после** `build` (workspace синхронизируется с исходниками при build; syntax до build проверяет старое состояние).
- **Фон синтакс-проверки**: ~4561 issue (INFO 175 / WARNING 3609 / ERROR 777) — существующее состояние конфигурации. Критерий приёмки правок: **новых issues нет**.
- **Режимы build**: `full-rebuild` (~7:45) и «no changes» — рабочие; **инкрементальный partial load падает** («Ошибка чтения файла-списка», 1cv8 умирает за ~4 с). Кодировка listFile и командная строка **не причина** (реальная cmdline перехвачена — идентична работающей ручной; тот же listFile из PowerShell грузится во всех вариантах запуска). Причина — обвязка запуска дочернего процесса в v8-runner (env/job/дескрипторы); тексты issues — `temp/v8-runner-issues.md`, до фикса использовать `--full-rebuild`.
- `execution_timeout: 1800000` в `v8project.yaml` — full-rebuild не влезает в дефолтные 5 мин (top-level ключи local-overlay не поддерживает).
- **MCP-сервер** (`mcp serve http`, порт 3000): старт foreground-паттерном `ssh win1c "cd C:\progs\edt\fabrProject\repo; C:\tools\v8-runner\v8-runner.exe mcp serve http"` — ssh-обёртка уходит в background, сервер **выживает** при её отвале (`Start-Process -WindowStyle Hidden` умирает). Сервер **кэширует конфиг при старте** — правки `v8project*.yaml` требуют рестарта (kill + поднять). Инструменты подхватываются сессией opencode динамически, рестарт сессии не нужен.

## Воркфлоу разработки: OpenSpec + superpowers TDD

Спецификации — **OpenSpec** (root = корень репо), реализация — **superpowers TDD**. Работа — в **основном чекауте** репо на change-ветках, не в worktree (MCP v8-runner привязан к каталогу репо; параллельных сессий нет).

Пайплайн change'а:

1. Запрос Дмитрия → уточнения (при неясности — brainstorming).
2. `openspec-propose` — артефакты в `openspec/changes/<change>/`: proposal, specs-дельта, design, tasks. Первый change по существующему объекту включает **baseline-спеку** его текущего поведения. **СТОП после планирования** — код в этом же ответе не править.
3. Аппрув — подтверждение Дмитрия по артефактам в диалоге (не коммит на main).
4. Ветка: `git switch -c <область>/<change>` от `dev`, коммит артефактов. **Перед `git switch` предупредить Дмитрия**: в EDT может быть открыт проект — переключение ветки под ним меняет исходники.
5. Реализация — superpowers TDD. «Тест» в этом репо:
   - `build_project` (MCP) — сборка в docker_fabrica; упавшая сборка = провал;
   - `check_syntax_edt` (MCP) — синтаксис модулей;
   - приёмка — `launch_app` (тонкий клиент docker_fabrica) глазами Дмитрия;
   - YAxUnit — заводим при **первом change с бизнес-логикой** (алгоритм, расчёт, проведение, обмен); правки форм/макетов/представлений — глаза остаются валидной приёмкой и после;
   - Vanessa Automation — при первых серийных UI-приёмках (частые правки форм с риском регресса).
6. `openspec-archive-change` — финальная задача change: `specs/` обновляются, change уходит в `openspec/changes/archive/`.
7. Merge change-ветки в `dev`, затем `build` (docker_fabrica соответствует dev).
8. Релиз — только по явной команде (см. раздел «Релиз в прод»).

Правила воркфлоу:

- Разовые правки конфигурации — тоже через change; чистое чтение/анализ исходников — вне процесса.
- После смены ветки — `build --full-rebuild` (восстановление инкрементального состояния).
- `dump_config` — только когда правки сделаны руками в Конфигураторе (EDT пишет в исходники сам).
- `convert` — только для объектов, сгенерированных навыками Широкова (Designer XML → EDT).

Скилы по этапам (superpowers обязательны — загружаются в каждую сессию; проектные — из `.opencode/skills/`):

| Этап | Скил |
|---|---|
| Уточнение запроса, план прогона | `brainstorming` (при неясности) |
| Коммиты | `git-commit` (conventional) |
| Артефакты change | `openspec-propose` |
| Архивация change | `openspec-archive-change` (+ `openspec-sync-specs`) |
| Сборка/синтаксис/запуск/диагностика v8-runner | `v8-runner` (references: project-workflows, troubleshooting) |
| Падения, неожиданное поведение | `systematic-debugging` (до предложенных фиксов) |
| Реализация | `test-driven-development` (адаптировано: до YAxUnit «тест» = build + check_syntax + приёмка глазами) |
| Перед докладом «готово» | `verification-before-completion` |

## Релиз в прод (форма A)

Полный авторелиз по явной команде Дмитрия («релизь»): агент по ssh win1c запускает `scripts/release.ps1` (реализуем отдельным change'ом; до него — та же процедура вручную):

1. `v8-runner build --full-rebuild` из `main` — гарантия «dev-база = git» в момент релиза;
2. `1cv8 DESIGNER /S 10.10.234.102/docker_fabrica /DumpCfg` — релизный `.cf`;
3. `1cv8 DESIGNER /S 16X-1CBUH02.one.local/Fabrika /DumpCfg` — **бэкап прода** (обязателен; откат = `/LoadCfg` бэкапа);
4. проверка активных сессий в проде: есть сессии → стоп и вопрос «динамически или ждём окна?»;
5. `/LoadCfg` релизного `.cf` → `/UpdateDBCfg` (каждый ключ — отдельный запуск: batch-Designer выполняет только последнюю команду строки);
6. отчёт: версии конфигурации до/после, вошедшие коммиты.

Предусловия: права `user069` на Fabrika — настраивает Дмитрий.

## Маршрутизация задач

| Задача | Инструмент |
|---|---|
| Анализ/правки существующих объектов конфигурации | агент правит **EDT-исходники напрямую** (`.mdo`, `.form`) — навыки Широкова использовать на Designer XML-копиях (см. convert) |
| Генерация нового объекта (форма/роль/СКД/XDTO/подсистема/база-мета) | навыки-компиляторы Широкова → Designer XML → см. convert ниже |
| `mxl-*` (макеты табличных документов) | навыки Широкова напрямую на Linux (MXL — платформенный формат, не зависит от Designer/EDT) |
| Сборка ИБ, загрузка исходников | MCP tool `build_project` (v8-runner; цель — docker_fabrica) |
| Проверка синтаксиса | MCP tool `check_syntax_edt` (форматы designer-* не применимы к конфигурации — она в EDT) |
| Тесты YAxUnit / Vanessa | MCP tool `run_all_tests` / `run_module_tests` (движок заведём позже) |
| Выгрузка изменений ИБ → EDT-исходники | MCP tool `dump_config` (только для правок из Конфигуратора) |
| Запуск 1С, веб-тестирование | MCP tool `launch_app`; веб — навыки `web-publish` / `web-test` |
| Релизные артефакты (`.cf`/`.cfe`/`.epf`/`.erf`) | `v8-runner make` недоступен для `format=EDT`; релиз в прод — Designer batch через релиз-скрипт (см. «Релиз в прод») |

## Convert (EDT ↔ Designer XML) — по требованию

`v8-runner convert` — CLI-only, на Windows. Когда агент сгенерировал Designer XML и нужно получить EDT-файлы (или для анализа нужен Designer XML от EDT):

1. Положи сгенерированный XML (или пометь source-set) в каталог на шаре, доступный Windows.
2. Дай пользователю команду для запуска на Windows (PowerShell, каталог проекта):
   ```powershell
   v8-runner convert [--source-set <name>] --output build-xml
   ```
3. Результат: `build-xml/<sourceSet>/designer/` (или `.../edt/` для обратного направления) — читай оттуда.
4. Round-trip для правок существующих объектов не использовать (шум в git, нормализация XML) — правки только напрямую в EDT.

## Правила работы с проектом

- Не выполнять `init`/`config init`/`tools download` без пользователя — они Windows-only, разовые.
- MCP `v8-runner` недоступен → агент проверяет порт 3000 (`curl --noproxy '*' http://16x-testdeductor01.one.local:3000/mcp`): **порт свободен и процесса v8-runner нет → стартует сервер сам** по ssh win1c foreground-паттерном (команда — в разделе «Сборка v8-runner»), ждёт ответа и докладывает. Порт занят или старт не удался → докладывает и **не трогает** (чужие процессы на порту не убивать).
- Windows-машина: `16x-testdeductor01.one.local` (10.10.216.33), SSH-алиас `win1c`, доступна SMB/RDP/SSH. Дефолтный shell по ssh — PowerShell 5.1: `&&` не работает, разделять команды через `;`.
- Запуск MCP — агент стартует по ssh (см. выше); ручной вариант: в RDP `cd C:\progs\edt\fabrProject\repo; v8-runner mcp serve http` (консоль не закрывать). Лаунчер (`mcp-serve.ps1` + Task Scheduler при логоне user069) — в очереди инфраструктурных changes.
- Рабочая база Fabrika — агенту не принадлежит ни в каком виде (см. «Модель»).

## Хвосты (по состоянию на 2026-12-11, после тестового прогона)

1. `fix/reestr-glossab` — WIP-ветка с правками отчёта «РеестрПлатежейСогласование» (WIP Дмитрия) — судьбу решает Дмитрий (merge в dev / держать / удалить).
2. Стэши: `stash`, `hide_fill_dds` — не трогать без команды Дмитрия.
3. `main` ↔ `origin/main` (ahead 7 / behind 1, на origin дубль коммита «Переход на 8.3.27») — синхронизация, решение Дмитрия.
4. Issues в v8-runner: (а) искажение кавычек `connection` в cmdline; (б) partial load падает только из-под v8-runner (cmdline идентична работающей ручной) — **тексты готовы в `temp/v8-runner-issues.md`**, публикует Дмитрий.

Первый тестовый прогон цикла разработки (2026-12-09…11) пройден полностью: change `add-feshnonline-org-type` (архив `openspec/changes/archive/2026-12-11-*`, спека `specs/enums/tip-organizacii`). Журнал затыков и тайминги — `temp/agent-todos/test-run-2026-12-09.md`.

## Очередь инфраструктурных changes (OpenSpec)

1. ~~Podman-кластер 1С~~ — **выполнен вне OpenSpec**: кластер 10.10.234.102 жив (ragent/rmngr/rphost, порты 1540/1541/1560:1591), полный прогон `build_project` + `check_syntax_edt` прошёл 2026-12-09. Кластером владеет юзер `share` (rootless podman, доступа у агента нет).
2. **Лаунчер MCP v8-runner**: `mcp-serve.ps1` + задача Task Scheduler на win1c (логон user069) — сейчас старт foreground-ssh руками агента.
3. **Релиз-скрипт** `scripts/release.ps1` (форма A) — предусловие: права `user069` на Fabrika.

Отложено: YAxUnit (первый change с бизнес-логикой), Vanessa (серийные UI-приёмки).
