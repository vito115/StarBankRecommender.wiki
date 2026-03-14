# Архитектура приложения

## Диаграмма компонентов

<img width="691" height="971" alt="components drawio" src="https://github.com/user-attachments/assets/1a2930b9-db23-442b-b0f8-06a810e6d60f" />


## Диаграмма деятельности (Activity Diagram)

<img width="361" height="890" alt="activity drawio" src="https://github.com/user-attachments/assets/b2d84a3b-8e2b-4573-829f-2214b8b2b31a" />


## Описание компонентов

### Контроллеры
- **RecommendationController** — принимает запросы на получение рекомендаций
- **RuleController** — управление динамическими правилами и статистикой
- **ManagementController** — управление кэшем и информация о сервисе

### Сервисы
- **RecommendationService** — собирает рекомендации из всех правил
- **DynamicRuleService** — CRUD операции для динамических правил
- **RuleStatisticService** — работа со статистикой срабатываний
- **ClientSearchService** — поиск клиентов для Telegram-бота
- **DynamicRuleExecutor** — выполнение динамических правил

### Репозитории
- **RecommendationsRepository** — чтение из H2 (транзакции клиентов)
- **DynamicRuleRepository** — работа с правилами в PostgreSQL (JPA)
- **RuleStatisticRepository** — работа со статистикой

### Базы данных
- **H2 Database** — данные о клиентах, продуктах, транзакциях (только чтение)
- **PostgreSQL** — динамические правила и статистика (чтение/запись)

### Внешние системы
- **Telegram Bot** — интерфейс для пользователей