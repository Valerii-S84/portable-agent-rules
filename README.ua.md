# Портативний набір правил `.agent/`

Цей репозиторій містить портативний `.agent/` bundle для кодових
агентів. Він відокремлює універсальні правила роботи від
project-specific конфігурації, щоб той самий базовий policy layer
можна було переносити між репозиторіями без переписування правил.

## Структура

```text
.agent/
├── AGENTS.md                    # Єдина точка входу і порядок читання
├── CHANGELOG.md                 # Історія версій bundle
├── COMPLIANCE_CHECKLIST.md      # Додатковий стартовий аудит для bundle
├── core/
│   ├── WORK_SCOPE.md            # Межі scope для будь-якої задачі
│   ├── DEFINITION_OF_DONE.md    # Критерії завершення і статуси
│   ├── TASK_OUTPUT_FORMAT.md    # Обов'язковий формат фінальної відповіді
│   ├── AUTO_CHECKLIST.md        # Передзакривальний чекліст
│   ├── SECURITY_RULES.md        # Універсальна security-матриця
│   ├── GIT_WORKFLOW.md          # Універсальні git і review правила
│   └── PRINCIPLES.md            # Мовно-незалежні інженерні принципи
└── project/
    ├── PROJECT_CONTEXT.md       # Stack, команди і обмеження конкретного репо
    └── CODE_STYLE.md            # Мовно-специфічні стильові налаштування
```

Додатковий файл у корені релізу:

- `AGENTS.md` це compatibility wrapper, який спрямовує агента в
  `.agent/AGENTS.md`.

## Розгортання в новому репозиторії

1. Скопіюй bundle в цільовий репозиторій.

   ```bash
   cd /path/to/your-repo
   cp -R /path/to/agent-rules/.agent .
   cp /path/to/agent-rules/AGENTS.md .
   ```

2. Заповни project-specific контекст.

   ```bash
   ${EDITOR:-vi} .agent/project/PROJECT_CONTEXT.md
   ${EDITOR:-vi} .agent/project/CODE_STYLE.md
   ```

3. Перевір, що обов'язкових placeholder-ів не залишилося.

   ```bash
   rg -n '\[FILL_PER_PROJECT\]' .agent/project
   ```

## Що заповнити після розгортання

У `.agent/project/PROJECT_CONTEXT.md` заповни:

- ідентичність проєкту і стек: назва проєкту, основні мови,
  runtime, ключові фреймворки, сховища даних, базова мова
  інтерфейсу;
- структуру репозиторію: entrypoints, source-папки, test-папки,
  config або infra-шляхи, protected paths;
- ключові команди: test, lint, build і локальний запуск;
- зовнішні залежності: сторонні системи, режим доступу і робочі
  примітки;
- обмеження проєкту: де лежать секрети, межі deploy, операції що
  потребують підтвердження, заборонені середовища й дії;
- git-налаштування: protected branch, branching strategy, merge
  strategy, формат PR title, вимоги до PR.

У `.agent/project/CODE_STYLE.md` заповни:

- `primary_language` і `active_sections`;
- formatter, linter, typing, test і мовно-специфічні правила лише
  для мов, які реально використовуються в репозиторії;
- невикористані мовні секції познач як `Not used in this repo.`

## Перевірка готовності

Запусти:

```bash
rg -n '\[FILL_PER_PROJECT\]' .agent/project
```

Якщо команда нічого не повертає, project-layer готовий до старту
агента. Для суворішої перевірки пройди
[COMPLIANCE_CHECKLIST.md](.agent/COMPLIANCE_CHECKLIST.md).

## Сумісність

Цей набір розрахований на агентів, які можуть читати Markdown у
репозиторії та переходити за локальними шляхами, зокрема:

- Claude Code
- Cursor
- GitHub Copilot
- Codex
- Windsurf

## Ліцензія

Поширюється під [MIT License](LICENSE).
