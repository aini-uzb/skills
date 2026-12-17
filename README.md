# Claude Code — скиллы и плагины команды

Коллекция скиллов (skills) и команд (commands) для **Claude Code**, собранная с рабочей машины, чтобы все в команде могли ими пользоваться.

> **Что это.** Здесь лежат исходники скиллов: файлы `SKILL.md`, скрипты, шаблоны, секции и документация. Это то, что расширяет возможности Claude Code: ревью кода, дизайн, QA, работа с браузером, iOS, деплой и т.д.

---

## ⚠️ Важно про безопасность

Это **публичный** репозиторий. При сборке из него намеренно **исключены**:

- `node_modules/` и собранные бинарники (`dist/`, `*.exe` — по 90–95 МБ) — пересоздаются установкой, не являются исходниками;
- любые секреты: `.env`, ключи, токены, `.credentials.json` (см. `.gitignore`);
- личный конфиг `~/.claude/settings.json` — в нём пути к приватным проектам и секретным файлам, он **не публикуется**.

Проведено сканирование на секреты: реальных ключей/токенов нет. Все совпадения вроде `AKIAIOSFODNN7EXAMPLE` или `ghp_abcdef...` — это заведомо примеры и тест-фикстуры скилла безопасности `cso`.

**Перед каждым пушем** проверяйте, что не добавляете реальные `.env`, ключи или токены.

---

## Как пользоваться (для коллег)

Скиллы Claude Code читает из `~/.claude/skills/`. Чтобы подключить всё отсюда:

```powershell
# 1. Клонировать репозиторий
git clone https://github.com/aini-uzb/skills.git

# 2. Скопировать нужные скиллы в свой профиль Claude Code
#    (Windows, PowerShell)
Copy-Item -Recurse -Force .\skills\* "$env:USERPROFILE\.claude\skills\"
Copy-Item -Recurse -Force .\commands\* "$env:USERPROFILE\.claude\commands\"
```

```bash
# macOS / Linux
cp -r ./skills/*   ~/.claude/skills/
cp -r ./commands/* ~/.claude/commands/
```

Набор **gstack** (большинство скиллов ниже) ставится своим установщиком — см. `skills/gstack/README.md` и `skills/gstack/setup`. Он доустанавливает зависимости и пересобирает бинарники, которые здесь исключены.

---

## Структура

```
skills/      — 60 скиллов (набор gstack + code-graph)
commands/    — пользовательские слэш-команды (/graph, /init-graph)
```

---

## Каталог скиллов (файлы в этом репозитории)

Почти всё — набор **gstack** (MIT License, © 2026 Garry Tan; см. `skills/gstack/LICENSE`).

### Планирование и ревью
| Скилл | Назначение |
|---|---|
| `autoplan` | Авто-пайплайн ревью: CEO + дизайн + инженерное + DX ревью подряд |
| `review` | Ревью PR перед мержем |
| `plan-ceo-review` | Ревью плана в режиме CEO/основателя |
| `plan-eng-review` | Ревью плана в режиме инженерного менеджера |
| `plan-design-review` | Ревью плана глазами дизайнера |
| `plan-devex-review` | Ревью плана по developer experience |
| `plan-tune` | Самонастройка чувствительности вопросов |
| `spec` | Превращает размытую идею в точную спецификацию за 5 фаз |
| `office-hours` | YC Office Hours — два режима |
| `retro` | Еженедельная инженерная ретроспектива |

### Дизайн
| Скилл | Назначение |
|---|---|
| `design-consultation` | Консультация по дизайну: предлагает целую дизайн-систему |
| `design-html` | Финализация дизайна: production-качество HTML/CSS |
| `design-review` | QA глазами дизайнера: находит и чинит визуальные проблемы |
| `design-shotgun` | Генерация нескольких дизайн-вариантов и сравнение |
| `responsive-craft` | Адаптивная вёрстка сайтов и веб-приложений |
| `diagram` | Из текста/mermaid → диаграмма (.excalidraw + SVG/PNG) |
| `make-pdf` | Markdown → PDF публикационного качества |

### Качество, отладка, безопасность
| Скилл | Назначение |
|---|---|
| `qa` | Чинит баги: браузер/API/CLI/job/worker/webhook |
| `qa-only` | Только репортит баги (без правок) |
| `investigate` | Системная отладка с поиском корневой причины |
| `cso` | Аудит безопасности: статические находки + репро/починка |
| `health` | Дашборд качества кода |
| `test-audit` | Поиск малоценных/дублирующих тестов |
| `benchmark` | Детект регрессий веб-производительности |
| `benchmark-models` | Кросс-модельный бенчмарк скиллов gstack |
| `careful` | Предохранители для разрушительных команд |
| `guard` | Полный безопасный режим: предупреждения + ограничение правок директорией |
| `freeze` | Ограничить правки одной директорией на сессию |

### Браузер и данные
| Скилл | Назначение |
|---|---|
| `browse` | Управление реальным браузером через Aside |
| `scrape` | Сбор данных со страницы через уже залогиненные сессии |
| `skillify` | Превратить успешный `/scrape` в постоянный browser-скилл |
| `connect-chrome` / `open-gstack-browser` | Запуск GStack Browser (управляемый ИИ Chromium) |
| `setup-browser-cookies` | Импорт cookies из вашего Chromium в headless-сессию |
| `pair-agent` | Спарить удалённого ИИ-агента с вашим браузером |

### Код и граф зависимостей
| Скилл | Назначение |
|---|---|
| `code-graph` | Анализ кодовой базы и граф зависимостей (проверка влияния правок) |
| `deslop-shared-libs` | Поиск полезных выносов в общий код |
| `codex` | Обёртка над OpenAI Codex CLI — три режима |
| `learn` | Управление «обучениями» (learnings) проекта |
| `context-save` / `context-restore` | Сохранить/восстановить рабочий контекст |

### Деплой и релизы
| Скилл | Назначение |
|---|---|
| `ship` | Ship-воркфлоу: тесты, ревью, VERSION, CHANGELOG, commit, push, PR |
| `land-and-deploy` | Воркфлоу «приземлить и задеплоить» |
| `landing-report` | Read-only дашборд очереди ship |
| `canary` | Пост-деплой canary-мониторинг |
| `setup-deploy` | Настройка параметров деплоя для `/land-and-deploy` |
| `document-generate` | Генерация недостающей документации с нуля |
| `document-release` | Аудит релизной документации |

### iOS
| Скилл | Назначение |
|---|---|
| `ios-qa` | Live-device QA для SwiftUI-приложений |
| `ios-fix` | Автономный багфиксер для iOS |
| `ios-design-review` | Визуальный аудит iOS-приложений на реальном устройстве |
| `ios-clean` | Удаление DebugBridge SPM и `#if DEBUG` обвязки |
| `ios-sync` | Пересборка iOS debug-bridge под свежие шаблоны gstack |

### gbrain и служебное
| Скилл | Назначение |
|---|---|
| `setup-gbrain` / `sync-gbrain` | Настройка и синхронизация gbrain |
| `gstack` / `_gstack-command` | Роутер набора gstack |
| `gstack-upgrade` | Обновление gstack до последней версии |

### Команды (`commands/`)
| Команда | Назначение |
|---|---|
| `/graph` | Запрос к Code Graph |
| `/init-graph` | Инициализация Code Graph |

---

## Плагины, встроенные в приложение Claude Code

Эти скиллы поставляются **вместе с приложением Claude Code** (marketplace-плагины) и отдельными файлами на диске не лежат — поэтому здесь приведён их каталог. Ставятся через меню плагинов Claude Code (`/plugin`).

### `superpowers` — процессные скиллы
`brainstorming` (мозговой штурм перед любой новой работой), `systematic-debugging`, `test-driven-development`, `writing-plans`, `executing-plans`, `subagent-driven-development`, `dispatching-parallel-agents`, `using-git-worktrees`, `requesting-code-review`, `receiving-code-review`, `verification-before-completion`, `finishing-a-development-branch`, `writing-skills`, `using-superpowers`, `diagnosing-superpowers`.

### `anthropic-skills` — официальные скиллы Anthropic
Работа с файлами: `docx` (Word), `xlsx` (Excel), `pptx` (PowerPoint), `pdf`, `docs` (документы), `google-workspace` (Google Docs/Sheets/Slides).
Исследование и память: `deep-research`, `consolidate-memory`, `import-memory`, `explain-usage`.
Браузер и устройство: `built-in-browser`, `chrome-browser`, `computer-use`, `android-widget-builder`, `iphone-widget-builder`.
Прочее: `skill-creator`, `setup-claude`, `morning`.

### Другие плагины
- `frontend-design` — выразительный, осмысленный визуальный дизайн UI.
- `humanizer` — переписывает «ИИ-шный» текст в живой, человеческий.
- `dataviz` — правила построения графиков, дашбордов, палитр (читать до написания любого кода визуализации).

---

## Лицензии

- Набор **gstack** — MIT License, © 2026 Garry Tan (`skills/gstack/LICENSE`, `skills/gstack/NOTICE.md`).
- Встроенные плагины (`anthropic-skills`, `superpowers`, `frontend-design`, `humanizer`, `dataviz`) принадлежат их авторам и ставятся через marketplace Claude Code.
