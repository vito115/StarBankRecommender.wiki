# Развертывание приложения

## Необходимые сервисы

### 1. Java Runtime Environment
- **Версия:** Java 17 или выше
- **Проверка:** `java -version`

### 2. PostgreSQL
- **Версия:** 14 или выше
- **База данных:** `star_rules` (должна быть создана)
- **Пользователь:** `postgres` (может быть изменен через переменные среды)

### 3. H2 Database
- Встраиваемая база данных, отдельной установки не требует
- Файл базы `transaction.mv.db` должен лежать в корне проекта

### 4. Telegram Bot
- Токен бота, полученный от @BotFather

## Сборка JAR-архива

```bash
# Клонировать репозиторий
git clone https://github.com/vito115/StarBankRecommender.git
cd StarBankRecommender

# Собрать проект (Maven)
./mvnw clean package