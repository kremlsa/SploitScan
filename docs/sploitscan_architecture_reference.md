# Справка по архитектуре SploitScan

## Точки входа и CLI

- Пакет можно запускать как модуль (`python -m sploitscan`) или как скрипт (`python sploitscan.py`) — оба варианта лишь проксируют вызов `cli()`.

- Функция `main()` orchestrates полный цикл: загрузка конфигурации, опциональный импорт CVE из файлов/директорий, получение данных из внешних источников, агрегация эксплойтов, вызов AI, вычисление приоритета и экспорт результатов.

- `_public_exploits_bundle()` объединяет GitHub PoC, VulnCheck, Exploit-DB, Nuclei и Metasploit, включая GitHub-фолбэк по ссылкам из CVE.

- CLI поддерживает аргументы для экспорта (`--export`), выбора AI-провайдера (`--ai`), импорта (`--import-file/--type`, `--input-dir`), ключевых слов (`--keywords`), загрузки локальной базы (`--local-database`), fast mode и ограничения методов (`--methods`).

### Входы/выходы CLI
- **Входы:** список CVE, пути к отчётам/директориям, конфигурация, флаги режима.
- **Выходы:** консольный вывод, список результатов `all_results`, опционально файлы JSON/CSV/HTML.

## Конфигурация и управление путями

- `load_config()` ищет `config.json` в заданном порядке (аргумент CLI, переменная окружения, каталог пакета, пользовательские и системные пути), нормализует устаревшие ключи и объединяет с дефолтами (ключи API, каталог локальной базы).

- `get_cve_repo_dir()` и `get_cve_local_dir()` вычисляют расположение локального клона `cvelistV5`, учитывая `local_database_dir` из конфигурации.

## Импорт и поиск CVE

- Модуль `importers` распознаёт простые списки CVE и форматы Nessus, Nexpose, OpenVAS, Docker SARIF; извлекает идентификаторы и возвращает уникальный список. Есть обход каталогов и поиск CVE внутри отчётов произвольного формата по регулярному выражению.

- `clone_cvelistV5_repo()` клонирует/обновляет локальный репозиторий CVE List V5, а `grep_local_db()` выполняет параллельный поиск JSON по ключевым словам.

- `search_cve_by_keywords()` комбинирует результаты локального поиска, CISA KEV и Nuclei NDJSON, требуя наличия всех ключевых слов.

## Слой получения данных

### Общие утилиты
- `fetchers.common` стандартизирует HTTP-запросы и потоковую загрузку NDJSON, везде возвращая кортеж `(данные, ошибка)`.

### Источники и I/O

| Модуль | Вход | Выход | Внешний источник |
| --- | --- | --- | --- |
| `fetchers.cve` | `cve_id`, опционально `config` | CVE JSON из GitHub или локальной копии | `CVE_GITHUB_URL` (raw GitHub) или локальный `cvelistV5` путь |
| `fetchers.epss` | `cve_id` | JSON с EPSS-оценкой | FIRST EPSS API |
| `fetchers.cisa` | — | Аннотированный JSON KEV + helper извлечения CVE | CISA Known Exploited Vulnerabilities feed |
| `fetchers.github_poc` | `cve_id` | JSON с PoC GitHub-ссылками | PoC-in-GitHub API |
| `fetchers.vulncheck` | `cve_id`, конфиг | JSON VulnCheck (требуется API-ключ) | VulnCheck KEV API |
| `fetchers.exploitdb` | `cve_id` | Список {`id`, `date`} | Exploit-DB CSV индекс |
| `fetchers.nuclei` | `cve_id` | Метаданные шаблона/URL | ProjectDiscovery Nuclei NDJSON, GitHub code search, raw templates |
| `fetchers.metasploit` | `cve_id` | Список модулей + статистика по типам | Rapid7 `modules_metadata_base.json` (GitHub) |
| `fetchers.hackerone` | `cve_id` | GraphQL ответ с rank/статистикой | HackerOne GraphQL endpoint |

## Обработка и аналитика

- `compile_cve_details()` собирает текстовую выжимку (публикация, описание, CVSS, EPSS, CISA, эксплойты, ссылки) для передачи в AI и экспорты.

- `extract_cvss_info()` извлекает базовый балл/серьёзность/вектор из `cvelistV5`, включая fallback на ADP записи.

- `calculate_priority()` нормализует CVSS/EPSS, учитывает наличие CISA/публичных эксплойтов и возвращает буквенную оценку `A+`–`D` либо `None`.

## AI-подсистема

- `generate_ai_prompt()` формирует строгий четырёхсекционный промпт с инструкциями против галлюцинаций и включает исходные данные CVE.

- `get_risk_assessment()` выбирает провайдера (OpenAI, Google Gemini, xAI Grok, DeepSeek) и передаёт готовый промпт с учётом ключей из конфигурации; при ошибках возвращает диагностические сообщения.

- Каждый провайдер реализован отдельным модулем с одинаковой логикой: OpenAI/grok/deepseek используют OpenAI-совместимый клиент и ретраи, Google Gemini вызывает `genai` API.

## Представление и экспорт

- `display.py` выводит баннер, шапку CVE, секции с описанием, EPSS, статусом CISA, публичными эксплойтами (подсчёт по источникам), данными HackerOne, приоритетом и AI-отчётом со спиннером.

- Экспорт:
  - JSON — прямая сериализация `all_results` с генерацией имени файла.
  - CSV — формирование заголовков и строк, дополнительно гарантирует наличие поля `Risk Assessment`.
  - HTML — Jinja2-шаблон; перед рендером данные нормализуются (сортировки PoC/XDB, подсчёт эксплойтов, нормализация CVSS/EPSS).

- `utils.generate_filename()` создаёт имя файла с отметкой времени, при наличии каталога `/results` сохраняет туда; есть также утилиты форматирования дат и валидации CVE.

## Внешние базы знаний

Список основных внешних источников (Raw GitHub CVE, FIRST EPSS, CISA KEV, Nuclei, PoC-in-GitHub, VulnCheck KEV, Exploit-DB CSV, HackerOne GraphQL) сконцентрирован в `constants.py`.

---

Эта справка охватывает основные модули SploitScan: их задачи, входные и выходные данные, а также используемые внешние базы знаний и API.

