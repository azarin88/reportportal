# Интеграция автотестов с ReportPortal

## 1. Подготовка `docker-compose.yml`

Развернуть ReportPortal можно двумя способами:

### Вариант 1. Скачать и очистить официальный файл
1. Создать в корне проекта файл `docker-compose.yml` и скачать в него официальную конфигурацию:
   ```bash
   curl -L [https://raw.githubusercontent.com/reportportal/reportportal/master/docker-compose.yml](https://raw.githubusercontent.com/reportportal/reportportal/master/docker-compose.yml) -o docker-compose.yml
   ```
2. Убрать из файла лишние блоки и строки:
   * удалить строки `build` в 5 разделах: `migrations`, `ui`, `api`, `jobs`, `analyzer`;
   * удалить 3 тяжелых раздела анализатора целиком: `opensearch`, `analyzer-storage-init`, `analyzer` (остаются 7 сервисов: `gateway`, `postgres`, `rabbitmq`, `migrations`, `ui`, `api`, `jobs`);
   * удалить порт `443` в разделе `gateway`.

### Вариант 2. Взять готовый файл
Использовать готовый очищенный [docker-compose.yml](docker-compose.yml) из корня этого репозитория.

---

## 2. Запуск контейнеров, авторизация и получение ключей

1. Поднять контейнеры в корне проекта:
   ```bash
   docker compose up -d
   ```
2. Открыть в браузере `http://localhost:8080` и авторизоваться под одной из учетных записей:
   * `admin@reportportal.internal` / `erebus`
   * `default` / `1q2w3e`
3. Если данные не подходят, посмотреть актуальные логины напрямую в БД PostgreSQL:
   ```bash
   docker exec postgres psql -U rpuser -d reportportal -c "SELECT id, email FROM users;"
   ```
4. Получить ключи для подключения:
   * **API Key:** аватар профиля слева внизу → **Profile** → **API Keys** → **Generate API Key**.
   * **Project Key:** в левом меню **Project Settings** → **General** → поле **Project key** (по умолчанию `superadmin_personal`).

---

## 3. Настройка проекта

### 3.1. Зависимости (`build.gradle`)
Подключить зависимости `agent-java-junit5` и `logger-java-logback`, а другие инструменты логирования (например, `slf4j-simple`) удалить, чтобы избежать конфликтов. Готовый файл: [build.gradle](build.gradle).

### 3.2. Конфигурация подключения (`reportportal.properties`)
Шаблон файла берется в интерфейсе самого ReportPortal: **Profile → Configuration Examples → Java**. В него подставляются ваш `rp.api.key` и `rp.project`. Готовый файл: [src/test/resources/reportportal.properties](src/test/resources/reportportal.properties).

### 3.3. Конфигурация логирования (`logback.xml`)
Базовая настройка взята из официальной документации [reportportal/logger-java-logback](https://github.com/reportportal/logger-java-logback) (раздел *Configuration*). Дополнительно добавлен консольный аппендер `STDOUT` и уровень `INFO`, чтобы логи отображались и в консоли, и в отчете без лишнего `DEBUG`-мусора. Готовый файл: [src/test/resources/logback.xml](src/test/resources/logback.xml).

### 3.4. Подключение к тестам
Над тестовым классом добавлена аннотация `@ExtendWith(ReportPortalExtension.class)`.

---

## 4. Запуск тестов и просмотр отчета

1. Запустить тестируемое приложение на порту `9999`:
   ```bash
   java -jar artifacts/app-card-delivery.jar
   ```
2. Выполнить прогон тестов из корня проекта:
   ```bash
   gradlew clean test
   ```
3. Открыть `http://localhost:8080` → **Automated Launches**  → `Card Delivery Tests`.



## Что должно получиться. 
<img width="2549" height="1403" alt="msedge_FfaD4FWaTr" src="https://github.com/user-attachments/assets/f7c5221f-0019-419b-be98-8c5a0fb9d95a" />


<img width="2549" height="1403" alt="msedge_PEqcsPkcFU" src="https://github.com/user-attachments/assets/0628337d-c915-46cf-b190-44e0ecf9d722" />


<img width="2549" height="1403" alt="msedge_wxG61IaHAC" src="https://github.com/user-attachments/assets/0457719b-10a8-4cd1-91f4-4071ead5e631" />



