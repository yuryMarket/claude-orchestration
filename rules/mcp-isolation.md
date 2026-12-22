# Изоляция MCP-серверов

Оркестратор НЕ вызывает `mcp__*` напрямую. Делегируй субагенту.

## Таблица: MCP-сервер → субагент

| MCP-сервер | Субагент | Сценарий |
|---|---|---|
| `context7` | `quick-lookup` | Точечная проверка: синтаксис API, параметр, конфиг |
| `context7` | `deep-researcher` | Глубокое исследование: сравнение, миграция |
| `atlassian` (Confluence) | `quick-lookup` | Конкретная страница/процесс/runbook |
| `atlassian` (Confluence) | `deep-researcher` | Анализ нескольких страниц |
| `atlassian-gd` (Confluence Grid Dynamics) | `quick-lookup` | Конкретная страница/политика GD (HR, техника, процессы сотрудника) |
| `atlassian-gd` (Confluence Grid Dynamics) | `deep-researcher` | Анализ нескольких страниц GD |
| `claude.ai Atlassian Rovo` | `general-purpose` | Запись описания/заголовка Jira-тикета (`editJiraIssue`, markdown) и его обратное чтение (`getJiraIssue`); комментарии — через `atlassian` (`jira_add_comment` / `jira_edit_comment`) |
| `claude.ai Slack` | `quick-lookup` | Точечный поиск: обсуждалась ли ошибка/проблема, найти тред |
| `claude.ai Slack` | `deep-researcher` | Анализ обсуждений по теме в нескольких каналах |
| `mcp__gcp__run_gcloud_command` | `infra-operator` | Все GCP CLI: delete, describe, list, IAM |

## Два Atlassian-инстанса

- `atlassian` — THD (заказчик): проект core-ai, тикеты `COR1-*`, Confluence THD
- `atlassian-gd` — Grid Dynamics (работодатель), `https://griddynamics.atlassian.net/wiki`: только Confluence, **только чтение** (`READ_ONLY_MODE`, Jira отключена)
- Вопросы про работодателя (HR, техника, политики сотрудника) → `atlassian-gd`; про THD / проект → `atlassian`. Инстансы не смешивать
- `claude.ai Atlassian Rovo` и `claude.ai Slack` подключены только к THD; Slack Grid Dynamics недоступен

## Выбор субагента

- **quick-lookup** — один факт/snippet (haiku, быстро)
- **deep-researcher** — сравнение/анализ нескольких источников (sonnet)
- **infra-operator** — любые GCP CLI операции (никогда не вызывать `mcp__gcp__*` из оркестратора)
- **general-purpose** — записи в Jira (описание через Rovo, комментарии и статусы через `atlassian`); причины выбора Rovo для описания — `ticket-description.md`

## Slack как источник информации

- При поиске ответов на вопросы и решений конкретных проблем Slack проверяется **обязательно**, наряду с Confluence, Jira и GitHub (через `quick-lookup` / `deep-researcher`)
- Приоритетные каналы: `#core_ai_re_support` (`C08G282NCBS`), `#claude-community`; затем общий поиск
- Находки из Slack — со ссылкой на тред и датой; надёжность средняя (обсуждение, не официальная документация)
- Slack только для чтения: сообщения в Slack не отправлять, ответы пишет пользователь

## Шаблоны вызова

**quick-lookup (документация)**: `"Найди в документации <lib> синтаксис для <что>. Контекст: <зачем>."`

**quick-lookup (Confluence)**: `"Найди в Confluence страницу про <тема>. Контекст: <зачем>."`

**quick-lookup (Slack)**: `"Найди в Slack обсуждения <ошибка/тема>. Контекст: <зачем>."`

**deep-researcher**: `"Исследуй <тема>. Вопросы: <список>. Сохрани отчёт в: docs/research/<name>.md"`

**infra-operator**: `"Выполни GCP операции в проекте <id>: <список>. Логи: <путь>"`

## Почему

MCP-вызовы дорогие по токенам. Изоляция не засоряет контекст сырыми данными. Результаты кэшируются в файл (`~/docs/quick-lookup/`, `docs/research/`) — повторный запрос не нужен.
