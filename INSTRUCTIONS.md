# Магазин электроники · Практическая инструкция к заданиям 1–6

**Вариант.** В магазине учитывают проданные экземпляры техники. Для каждого сохраняют название, бренд, дату покупки и длительность гарантии в месяцах. Сайт вычисляет последний день гарантии и позволяет выбрать товары одного бренда.

**Если проект уже готов**, начните с проверки PHP, импортируйте данные один раз по разделу 1 и запустите сайт. Для защиты пройдите проверки в конце каждого раздела. **Если начинаете со skeleton.zip**, создайте отдельную папку, распакуйте в неё скелет и следуйте разделам по порядку. В приложении в конце документа приведён код файлов для воспроизведения решения без доступа к готовой папке.

| Задание | Что показать |
|---|---|
| 1. SQL и PDO | Связь таблиц, результат запроса в phpMyAdmin и класс Database |
| 2. MVC | Создание, просмотр и изменение одного товара |
| 3. Бизнес-логика | Расчёт на границе месяца, фильтр, сессию и callback |
| 4. API | JSON и отклонение POST |
| 5. Интерфейс | Список, форму и общий шаблон |
| 6. Git и отладка | Граф веток и трассировку в журнале |

## Подготовка

В macOS включите MySQL в XAMPP. Для локального phpMyAdmin запустите также Apache. Для самого сайта ниже используется встроенный сервер PHP. Команды рассчитаны на Bash или Zsh. При работе в другом каталоге замените путь в первой строке.

```bash
cd "/Volumes/Second SSD/danya/exam"
X=/Applications/XAMPP/xamppfiles/bin
"$X/php" -v
"$X/php" -m | grep -Ei '^(PDO|pdo_mysql|mbstring)$'
find . -name '*.php' -exec "$X/php" -l {} \;
```

Проверьте наличие PHP 8.2, всех трёх модулей и сообщений `No syntax errors detected`. В новом окне терминала повторите первые две строки. Composer и Xdebug не требуются.

1. Только для исходного скелета переименуйте папку `public` в `public_html`. Сохраните `app`, `config`, `views`, `logs`, `uploads` и `sql` рядом с ней. В готовом проекте структура уже настроена.
2. Выполните `mkdir -p logs uploads views/products && chmod 755 logs uploads`. Убедитесь, что пользователь, от которого работает PHP, может писать в оба каталога.
3. Сохраняйте файлы в UTF-8 без BOM. Лишние байты перед `<?php` мешают отправке заголовков и разбору JSON.
4. На хостинге выберите `public_html` корнем домена. Для Apache перенесите и скрытый файл `.htaccess`, включите поддержку правил перезаписи. Доступ к учебному сайту с реальными данными ограничьте на сервере.

## 1. Создать БД и подключить PDO

### 1.1. Создание и импорт

В [phpMyAdmin](http://localhost/phpmyadmin/) на уровне сервера откройте вкладку **SQL** и выполните содержимое `sql/create.sql`.

```sql
CREATE DATABASE electronics_exam CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Если хостинг выдаёт готовую базу, выберите её и используйте выданное имя в настройках. В пустой базе откройте **Импорт**, выберите `sql/dump.sql` и выполните импорт. Если таблицы уже есть, сначала проверьте их содержимое. Повторно загружать демонстрационные данные не нужно.

Вместо импорта через интерфейс можно выполнить обе операции в терминале для новой локальной базы.

```bash
"$X/mysql" -u root < sql/create.sql &&
"$X/mysql" -u root electronics_exam < sql/dump.sql
```

При наличии пароля добавьте `-p` после `-u root` в обеих командах. Пароль вводится по запросу.

### 1.2. Проверка связи

В `products` первичный ключ — `id`. В `warranties` внешний ключ `product_id` ссылается на него. Ограничение `UNIQUE` допускает максимум одну гарантию на экземпляр. Приложение создаёт обе записи в одной транзакции. Индекс по `brand` помогает отбирать товары.

```sql
SELECT p.id, p.name, p.brand, w.purchased_on, w.duration_months
FROM products p
JOIN warranties w ON w.product_id = p.id
ORDER BY p.id;
```

Сразу после импорта должно быть шесть строк. В phpMyAdmin откройте структуру `warranties` и покажите внешний ключ.

### 1.3. Сводный запрос

Сохраните запрос в `sql_dump.sql` в корне проекта. Выберите базу, откройте вкладку **SQL**, вставьте запрос и нажмите **Выполнить**.

```sql
SELECT p.brand,
       COUNT(w.id) AS warranty_count,
       ROUND(AVG(w.duration_months), 1) AS avg_months,
       SUM(DATE_ADD(w.purchased_on, INTERVAL w.duration_months MONTH) >= CURRENT_DATE) AS active_count,
       MAX(DATE_ADD(w.purchased_on, INTERVAL w.duration_months MONTH)) AS last_expiry
FROM products AS p
JOIN warranties AS w ON w.product_id = p.id
GROUP BY p.brand
HAVING COUNT(w.id) >= 2
ORDER BY p.brand;
```

`JOIN` связывает записи, `GROUP BY` собирает их по бренду, а `HAVING` оставляет группы минимум с двумя гарантиями. `SUM` суммирует единицы для действующих гарантий. Значение зависит от текущего дня. Остальные результаты на исходных данных можно сверить с таблицей.

| Бренд | Гарантий | Средний срок, мес. | Последний день самой поздней гарантии |
|---|---:|---:|---|
| Apple | 2 | 12 | 02.11.2027 |
| Samsung | 2 | 30 | 15.06.2028 |
| Sony | 2 | 18 | 20.03.2026 |

### 1.4. Подключение

1. Если `config/db.php` отсутствует, выполните `cp -n config/db.example.php config/db.php`. В исходном скелете замените демонстрационные настройки по образцу из приложения.
2. Настройте `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`. Локальный пример рассчитан на localhost, electronics_exam, root и пустой пароль. На хостинге укажите выданные реквизиты. Секреты храните вне Git.
3. В `app/core/Database.php` создайте PDO с кодировкой utf8mb4, режимом исключений, ассоциативными массивами и отключённой эмуляцией подготовленных запросов. При ошибке подключения передайте исходное исключение в RuntimeException.
4. В `public_html/index.php` подключите автозагрузку и вызовите `ErrorHandler::init()` до обращения к базе. В `config/app.php` выбран часовой пояс Москвы. Согласуйте его с часовым поясом сеанса БД, чтобы статус на границе суток совпадал с отчётом.

### Запуск сайта

После подготовки файлов приложения запустите сервер из корня проекта и оставьте терминал открытым.

```bash
"$X/php" -S 127.0.0.1:8080 -t public_html
```

Откройте [список товаров](http://127.0.0.1:8080/products/list). Для следующих команд используйте второе окно терминала. Остановить сервер можно сочетанием Ctrl+C.

## 2. Реализовать MVC и маршруты

1. В `app/core/Router.php` уберите регистрацию демонстрационных маршрутов Home и Api внутри dispatch. Регистрируйте адреса до вызова dispatch в точке входа.
2. Создайте `app/models/Product.php` с наследованием от Model. В общем SELECT соедините обе таблицы. В `getAll()` возвращайте список, в `getById()` выбирайте одну строку по ID через параметр запроса.
3. Реализуйте `create()` и `update()` через общий метод `save()`. Начните транзакцию. Для новой записи получите ID через `lastInsertId()` после INSERT в products. Используйте этот ID для warranties. Для изменения обновите обе таблицы по ID. Завершите через commit, при исключении выполните rollBack и передайте ошибку обработчику.
4. В `app/controllers/ProductController.php` метод `index()` получает данные модели и вызывает `View::render('products/list', ...)`. Метод `form()` открывает форму по GET и обрабатывает отправку по POST. После сохранения перенаправьте браузер на список, чтобы обновление страницы не повторяло вставку.
5. Зарегистрируйте маршруты в `public_html/index.php`. Число в скобках регулярного выражения роутер передаёт в form как аргумент.

| Метод | Путь | Действие |
|---|---|---|
| GET | `/` или `/products/list` | Список |
| GET, POST | `/products/create` | Новая запись |
| GET, POST | `/products/edit/1` | Редактирование товара № 1 |

**Проверка.** Создайте товар «Тестовые наушники», бренд Test, покупка 31.01.2024, срок 1 месяц. Измените срок на 2 месяца и обновите список. Убедитесь через SQL из пункта 1.2, что ID сохранился и у товара одна гарантия. Удаление в перечень операций задания не входит.

## 3. Рассчитать гарантию и запомнить фильтр

### Дата и статус

В SELECT модели добавьте выражение `DATE_ADD(w.purchased_on, INTERVAL w.duration_months MONTH) AS expires_on`. Сохраняйте в БД исходную дату и срок. После редактирования дата окончания вычисляется заново.

| Покупка | Срок | Ожидаемый результат |
|---|---:|---|
| 31.01.2024 | 1 месяц | 29.02.2024 |
| 31.01.2024 | 2 месяца | 31.03.2024 |
| 29.02.2024 | 12 месяцев | 28.02.2025 |

Если целевой месяц короче, берётся его последний день. Гарантия действует и в день окончания. Сортируйте по `expires_on DESC, p.id DESC`.

### Фильтр и сессия

1. Для страниц сайта вызовите `session_start()` до вывода HTML. Получите варианты брендов через `SELECT DISTINCT brand FROM products ORDER BY brand`.
2. В index сначала проверьте наличие параметра brand в GET. При его отсутствии возьмите значение из сессии. Проверьте бренд по списку и запишите выбор в `$_SESSION['brand']`.
3. Для выбранного бренда добавьте `WHERE p.brand = ?` и передайте значение в execute. При пустом значении верните все товары.
4. Выберите Sony и нажмите «Применить». Снова откройте `/products/list` без параметров в том же браузере. На исходных данных останутся две строки Sony. «Сбросить» передаёт пустое значение. После сохранения товара фильтр тоже очищается.

### Функция высшего порядка

В `app/helpers/functions.php` определите `processRows(array $rows, callable $transform)`. Она принимает другую функцию и передаёт её в array_map. В getAll передайте ей строки из fetchAll и callback, который добавляет каждой строке логическое поле active.

```php
$today = date('Y-m-d');
return processRows($stmt->fetchAll(), static function (array $row) use ($today) {
    $row['active'] = $row['expires_on'] >= $today;
    return $row;
});
```

Даты формата YYYY-MM-DD сравниваются в календарном порядке. В списке поле active определяет подпись статуса, в API оно возвращается как true или false.

## 4. Создать и проверить JSON API

Если выполняете работу с нуля и хотите писать API прямо в ветке, сначала завершите интерфейс из раздела 5, сделайте базовый коммит по разделу 6 и переключитесь на feature/api. Для уже готового проекта используйте порядок из раздела 6.

1. В `app/api.php` добавьте маршрут GET /api/products. Для других методов на этом пути верните HTTP 405, заголовок Allow со значением GET и JSON с сообщением.
2. Подключите файл в index.php до dispatch. В `app/controllers/ApiController.php` создайте метод products. Проверьте, что brand передан строкой, вызовите getAll и передайте результат в метод json базового контроллера.
3. Проверьте ответы во втором терминале при работающем сервере.

```bash
URL=http://127.0.0.1:8080/api/products
curl -i "$URL"
curl -i "$URL?brand=Sony"
curl -i -X POST "$URL"
curl -i "$URL?brand%5B%5D=Sony"
```

Ожидайте соответственно 200 со всеми товарами, 200 с товарами Sony, 405 и 400. В успешном ответе проверьте Content-Type, expires_on и active. API не использует фильтр браузерной сессии. Ограничение по методу оставляет чтение общедоступным.

## 5. Собрать страницы на шаблонизаторе скелета

1. В `views/layouts/main.php` подключите CSS и JS, вызовите `View::partial()` для шапки и подвала. Выведите `$content`, который формирует View::render.
2. В `views/products/list.php` создайте GET-форму выбора бренда, ссылку добавления и таблицу. Переберите rows через foreach. Для каждой строки соберите ссылку редактирования с её ID. Выводите пользовательский текст через функцию e.
3. В `views/products/form.php` создайте общую POST-форму с полями name, brand, purchased_on и duration_months. Добавьте скрытое поле csrf. В контроллере сравните токен с сохранённым в сессии через hash_equals.
4. Проверьте на сервере название длиной 1–120 символов, бренд 1–60, существующую дату не позднее сегодняшней и целый срок 1–120 месяцев. При ошибках покажите введённые значения и пояснения.
5. В `public_html/assets/css/style.css` оформите таблицу, статусы и поля. В `public_html/assets/js/app.js` обновляйте предварительную дату при вводе. Окончательный результат всегда рассчитывает SQL.

**Проверка.** На странице редактирования должны быть заполнены все поля. Попробуйте срок 0, затем 12. Сравните дату в форме и списке после сохранения. На узком экране проверьте прокрутку таблицы. Для отсутствующего ID ожидается 404.

## 6. Git и отладка

Команды рассчитаны на Bash или Zsh и новый репозиторий. API уже написан. Чтобы показать его добавление отдельным коммитом, исключите оба его файла из первого коммита. Точка входа подключает маршруты API только при наличии app/api.php, поэтому базовая версия работает самостоятельно.

### 1. Создайте основную ветку

```bash
cd "/Volumes/Second SSD/danya/exam"
git init -b main
printf '%s\n' '/logs/' '/config/db.php' '/uploads/*' '!/uploads/.gitkeep' '.DS_Store' '*.zip' >> .gitignore
git check-ignore -v logs/error.log config/db.php
git add app config public_html sql views uploads/.gitkeep sql_dump.sql .gitignore ':!app/api.php' ':!app/controllers/ApiController.php'
git status --short
```

Перед коммитом проверьте список файлов. Если API уже написан, оба его файла должны иметь отметку `??`. В индексе не должно быть `config/db.php` и логов. При запросе имени и почты задайте их через `git config user.name "Ваше имя"` и `git config user.email "ваша почта"`, затем повторите коммит.

```bash
git commit -m "Добавить учёт товаров и гарантий, фильтр и формы"
```

### 2. Добавьте API в отдельной ветке

```bash
git switch -c feature/api
```

Если вы начали со скелета и ещё не писали API, выполните раздел 4 сейчас. Для готового решения сразу добавьте оба файла.

```bash
git add app/api.php app/controllers/ApiController.php
git diff --cached --stat
git commit -m "Добавить GET /api/products с фильтром по бренду и проверкой метода"
```

### 3. Слейте ветки и покажите историю

```bash
git switch main
git merge --no-ff feature/api -m "Подключить API товаров"
git log --graph --oneline --decorate --all
```

Флаг --no-ff создаёт отдельный коммит слияния. Для демонстрации на GitHub или GitLab создайте пустой удалённый репозиторий без README. Подставьте его адрес вместо примера и отправьте обе ветки после проверки содержимого.

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main feature/api
```

### 4. Проверьте обработчик из терминала

Запустите отдельный PHP-процесс из корня проекта. Он использует тот же обработчик, что и сайт. Тестовое исключение не попадёт в исходники и не потребует открытого маршрута для отладки.

```bash
mkdir -p logs
chmod 755 logs
/Applications/XAMPP/xamppfiles/bin/php <<'PHP'
<?php
require 'app/core/ErrorHandler.php';
ErrorHandler::init();
function testWarrantyError(): void {
    echo 1 / 0;
}
testWarrantyError();
PHP
tail -n 25 logs/error.log
```

До команды tail ожидается только «Ошибка сервера». После неё в терминале должна появиться запись из файла с DivisionByZeroError, Stack trace и вызовом testWarrantyError. На другой системе замените путь к PHP на php.

## Если что-то пошло не так

| Симптом | Что проверить |
|---|---|
| php не найден | Задайте X в текущем терминале и вызывайте "$X/php" |
| Таблица уже существует | Проверьте выбранную БД и наличие строк до повторного импорта |
| Ошибка сервера | Из корня прочитайте `tail -n 25 logs/error.log`, проверьте MySQL и config/db.php |
| Нет файла журнала | До первой ошибки это нормально. Проверьте права на logs и владельца каталога |
| Главная работает, остальные адреса дают 404 | Проверьте корень public_html, .htaccess и mod_rewrite на Apache |
| В списке мало строк | Сбросьте фильтр и проверьте связь products.id с warranties.product_id |
| PHP сообщает о заголовках или JSON начинается с лишних символов | Уберите BOM и вывод до открывающего тега PHP |

## Приложение. Код файлов

Для восстановления из скелета раскройте нужный блок и скопируйте содержимое целиком в файл с указанным путём. Для нового config/db.php используйте образец config/db.example.php. Если редактор не раскрывает блоки, откройте Markdown как обычный текст. Запросы для sql/create.sql и sql_dump.sql приведены в разделе 1.

<details>
<summary><code>sql/dump.sql</code></summary>

```sql
SET NAMES utf8mb4;
CREATE TABLE products (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    brand VARCHAR(60) NOT NULL,
    INDEX (brand)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;

CREATE TABLE warranties (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    product_id INT UNSIGNED NOT NULL UNIQUE,
    purchased_on DATE NOT NULL,
    duration_months SMALLINT UNSIGNED NOT NULL CHECK (duration_months BETWEEN 1 AND 120),
    FOREIGN KEY (product_id) REFERENCES products(id) ON DELETE CASCADE
) ENGINE=InnoDB;

INSERT INTO products (id, name, brand) VALUES
(1,'Смартфон Galaxy S24','Samsung'),
(2,'Наушники WH-1000XM5','Sony'),
(3,'Ноутбук MacBook Air M3','Apple'),
(4,'Монитор Odyssey G5','Samsung'),
(5,'Камера Alpha 7 IV','Sony'),
(6,'Планшет iPad Air','Apple');

INSERT INTO warranties (product_id, purchased_on, duration_months) VALUES
(1,'2026-01-31',24),(2,'2025-03-20',12),(3,'2026-10-12',12),
(4,'2025-06-15',36),(5,'2024-02-29',24),(6,'2026-11-02',12);
```

</details>

<details>
<summary><code>config/db.example.php</code></summary>

```php
<?php
define('DB_HOST', getenv('DB_HOST') ?: 'localhost');
define('DB_NAME', getenv('DB_NAME') ?: 'electronics_exam');
define('DB_USER', getenv('DB_USER') ?: 'root');
define('DB_PASS', getenv('DB_PASS') !== false ? getenv('DB_PASS') : '');
```

</details>

<details>
<summary><code>config/app.php</code></summary>

```php
<?php
const APP_NAME = 'Контур';
date_default_timezone_set('Europe/Moscow');
```

</details>

<details>
<summary><code>app/core/Controller.php</code></summary>

```php
<?php
abstract class Controller
{
    protected function json(array $data, int $code = 200): void
    {
        http_response_code($code);
        header('Content-Type: application/json; charset=utf-8');
        echo json_encode($data, JSON_UNESCAPED_UNICODE);
    }

    protected function redirect(string $url): void
    {
        header('Location: ' . $url);
        exit;
    }
}
```

</details>

<details>
<summary><code>app/core/Database.php</code></summary>

```php
<?php
class Database
{
    private static ?PDO $instance = null;

    private function __construct() {}
    private function __clone() {}

    public static function getInstance(): PDO
    {
        if (self::$instance === null) {
            try {
                self::$instance = new PDO(
                    'mysql:host=' . DB_HOST . ';dbname=' . DB_NAME . ';charset=utf8mb4',
                    DB_USER,
                    DB_PASS,
                    [
                        PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
                        PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                        PDO::ATTR_EMULATE_PREPARES => false,
                    ]
                );
            } catch (PDOException $e) {
                throw new RuntimeException('Ошибка подключения к БД', 0, $e);
            }
        }
        return self::$instance;
    }
}
```

</details>

<details>
<summary><code>app/core/ErrorHandler.php</code></summary>

```php
<?php
class ErrorHandler
{
    public static function init(): void
    {
        ini_set('display_errors', '0');
        ini_set('zend.exception_ignore_args', '1');
        set_error_handler([self::class, 'handleError']);
        set_exception_handler([self::class, 'handleException']);
        register_shutdown_function([self::class, 'handleShutdown']);
    }

    public static function log(string $message): void
    {
        $logFile = __DIR__ . '/../../logs/error.log';
        $date = date('Y-m-d H:i:s');
        $trace = debug_backtrace(DEBUG_BACKTRACE_IGNORE_ARGS);
        $traceStr = '';
        foreach (array_slice($trace, 0, 5) as $i => $frame) {
            $traceStr .= sprintf(
                "#%d %s(%d): %s\n",
                $i,
                $frame['file'] ?? 'unknown',
                $frame['line'] ?? 0,
                $frame['function'] ?? 'unknown'
            );
        }
        $entry = "[$date] $message\n$traceStr\n" . str_repeat('-', 80) . "\n";
        file_put_contents($logFile, $entry, FILE_APPEND | LOCK_EX);
    }

    public static function handleError(int $errno, string $errstr, string $errfile, int $errline): bool
    {
        self::log("ERROR [$errno]: $errstr in $errfile:$errline");
        return true;
    }

    public static function handleException(Throwable $e): void
    {
        self::log((string) $e);
        http_response_code(500);
        if (str_starts_with($_SERVER['REQUEST_URI'] ?? '', '/api/')) {
            header('Content-Type: application/json; charset=utf-8');
            echo '{"error":"Ошибка сервера"}';
            return;
        }
        echo 'Ошибка сервера';
    }

    public static function handleShutdown(): void
    {
        $error = error_get_last();
        if ($error && in_array($error['type'], [E_ERROR, E_PARSE, E_CORE_ERROR])) {
            self::log("FATAL: {$error['message']} in {$error['file']}:{$error['line']}");
        }
    }
}
```

</details>

<details>
<summary><code>app/core/Model.php</code></summary>

```php
<?php
abstract class Model
{
    protected PDO $db;
    protected string $table = '';

    public function __construct()
    {
        $this->db = Database::getInstance();
    }

    public function getAll(): array
    {
        return $this->db->query("SELECT * FROM {$this->table}")->fetchAll();
    }

    public function getById(int $id): ?array
    {
        $stmt = $this->db->prepare("SELECT * FROM {$this->table} WHERE id = ?");
        $stmt->execute([$id]);
        return $stmt->fetch() ?: null;
    }
}
```

</details>

<details>
<summary><code>app/core/Router.php</code></summary>

```php
<?php
class Router
{
    private array $routes = [];

    public function add(string $method, string $pattern, string $controller, string $action): void
    {
        $this->routes[] = [
            'method' => strtoupper($method),
            'pattern' => $pattern,
            'controller' => $controller,
            'action' => $action,
        ];
    }

    public function dispatch(string $uri): void
    {
        $uri = parse_url($uri, PHP_URL_PATH);
        $method = $_SERVER['REQUEST_METHOD'];


        foreach ($this->routes as $route) {
            $pattern = '#^' . $route['pattern'] . '$#';
            if (preg_match($pattern, $uri, $matches) && $route['method'] === $method) {
                array_shift($matches);
                $controllerClass = $route['controller'] . 'Controller';
                $controllerFile = __DIR__ . '/../controllers/' . $controllerClass . '.php';

                if (file_exists($controllerFile)) {
                    require_once $controllerFile;
                    $controller = new $controllerClass();
                    call_user_func_array([$controller, $route['action']], $matches);
                    return;
                }
            }
        }

        http_response_code(404);
        View::render('errors/404');
    }
}
```

</details>

<details>
<summary><code>app/core/View.php</code></summary>

```php
<?php
class View
{
    public static function render(string $template, array $data = [], string $layout = 'main'): void
    {
        extract($data);

        ob_start();
        $templateFile = __DIR__ . '/../../views/' . $template . '.php';
        if (file_exists($templateFile)) {
            require $templateFile;
        } else {
            throw new Exception("View template not found: $template");
        }
        $content = ob_get_clean();

        require __DIR__ . '/../../views/layouts/' . $layout . '.php';
    }

    public static function partial(string $name, array $data = []): void
    {
        extract($data);
        $file = __DIR__ . '/../../views/partials/' . $name . '.php';
        if (file_exists($file)) {
            require $file;
        }
    }
}
```

</details>

<details>
<summary><code>app/helpers/functions.php</code></summary>

```php
<?php
function e(string $str): string
{
    return htmlspecialchars($str, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8');
}

function processRows(array $rows, callable $transform): array
{
    return array_map($transform, $rows);
}

function field(array $source, string $key): string
{
    return is_string($source[$key] ?? null) ? trim($source[$key]) : '';
}
```

</details>

<details>
<summary><code>app/models/Product.php</code></summary>

```php
<?php
class Product extends Model
{
    protected string $table = 'products';

    private const SELECT = 'SELECT p.id, p.name, p.brand, w.purchased_on, w.duration_months,
        DATE_ADD(w.purchased_on, INTERVAL w.duration_months MONTH) AS expires_on
        FROM products p JOIN warranties w ON w.product_id = p.id';

    public function getAll(string $brand = ''): array
    {
        $filter = $brand === '' ? '' : ' WHERE p.brand = ?';
        $stmt = $this->db->prepare(self::SELECT . $filter . ' ORDER BY expires_on DESC, p.id DESC');
        $stmt->execute($brand === '' ? [] : [$brand]);
        $today = date('Y-m-d');
        return processRows($stmt->fetchAll(), static function (array $row) use ($today) {
            $row['active'] = $row['expires_on'] >= $today;
            return $row;
        });
    }

    public function brands(): array
    {
        return $this->db->query('SELECT DISTINCT brand FROM products ORDER BY brand')->fetchAll(PDO::FETCH_COLUMN);
    }

    public function getById(int $id): ?array
    {
        $stmt = $this->db->prepare(self::SELECT . ' WHERE p.id = ?');
        $stmt->execute([$id]);
        return $stmt->fetch() ?: null;
    }

    public function create(array $data): int
    {
        return $this->save(null, $data);
    }

    public function update(int $id, array $data): void
    {
        $this->save($id, $data);
    }

    private function save(?int $id, array $data): int
    {
        $this->db->beginTransaction();
        try {
            $product = [$data['name'], $data['brand']];
            if ($id === null) {
                $this->db->prepare('INSERT INTO products (name, brand) VALUES (?, ?)')->execute($product);
                $id = (int) $this->db->lastInsertId();
                $sql = 'INSERT INTO warranties (purchased_on, duration_months, product_id) VALUES (?, ?, ?)';
            } else {
                $this->db->prepare('UPDATE products SET name=?, brand=? WHERE id=?')->execute([...$product, $id]);
                $sql = 'UPDATE warranties SET purchased_on=?, duration_months=? WHERE product_id=?';
            }
            $this->db->prepare($sql)->execute([$data['purchased_on'], $data['duration_months'], $id]);
            $this->db->commit();
            return $id;
        } catch (Throwable $error) {
            $this->db->rollBack();
            throw $error;
        }
    }
}
```

</details>

<details>
<summary><code>app/controllers/ProductController.php</code></summary>

```php
<?php
class ProductController extends Controller
{
    public function index(): void
    {
        $model = new Product();
        $brands = $model->brands();
        $brand = isset($_GET['brand']) ? field($_GET, 'brand') : ($_SESSION['brand'] ?? '');
        if (!in_array($brand, $brands, true)) {
            $brand = '';
        }
        $_SESSION['brand'] = $brand;
        $rows = $model->getAll($brand);
        $notice = $_SESSION['notice'] ?? '';
        unset($_SESSION['notice']);
        View::render('products/list', compact('rows', 'brands', 'brand', 'notice'));
    }

    public function form(?string $key = null): void
    {
        $model = new Product();
        $id = $key === null ? null : filter_var($key, FILTER_VALIDATE_INT);
        $data = $id === null
            ? ['name'=>'', 'brand'=>$_SESSION['brand'] ?? '', 'purchased_on'=>date('Y-m-d'), 'duration_months'=>12]
            : ($id ? $model->getById($id) : null);
        if (!$data) {
            http_response_code(404);
            View::render('errors/404');
            return;
        }

        $token = $_SESSION['csrf'] ??= bin2hex(random_bytes(32));
        $errors = [];
        if ($_SERVER['REQUEST_METHOD'] === 'POST') {
            if (!hash_equals($token, field($_POST, 'csrf'))) {
                http_response_code(403);
                echo 'Сессия истекла. Обновите страницу.';
                return;
            }
            foreach (['name','brand','purchased_on','duration_months'] as $name) {
                $data[$name] = field($_POST, $name);
            }
            foreach (['name'=>120, 'brand'=>60] as $name=>$limit) {
                if ($data[$name] === '' || !mb_check_encoding($data[$name], 'UTF-8') || mb_strlen($data[$name], 'UTF-8') > $limit) {
                    $errors[] = ($name === 'name' ? 'Название' : 'Бренд') . " — от 1 до $limit символов.";
                }
            }
            $day = $data['purchased_on'];
            if (!preg_match('/^[1-9][0-9]{3}-[0-9]{2}-[0-9]{2}$/D', $day)
                || (DateTimeImmutable::createFromFormat('!Y-m-d', $day) ?: null)?->format('Y-m-d') !== $day
                || $day > date('Y-m-d')) {
                $errors[] = 'Укажите существующую дату покупки не позднее сегодняшней.';
            }
            if (!filter_var($data['duration_months'], FILTER_VALIDATE_INT, ['options'=>['min_range'=>1,'max_range'=>120]])) {
                $errors[] = 'Срок гарантии должен составлять от 1 до 120 целых месяцев.';
            }
            if (!$errors) {
                if ($id === null) {
                    $model->create($data);
                } else {
                    $model->update($id, $data);
                }
                $_SESSION['notice'] = 'Сохранено — ' . $data['name'];
                unset($_SESSION['brand']);
                $this->redirect('/products/list');
            }
            http_response_code(422);
        }
        $title = $id ? 'Редактирование товара' : 'Новый товар';
        View::render('products/form', compact('data', 'errors', 'title', 'token'));
    }
}
```

</details>

<details>
<summary><code>public_html/index.php</code></summary>

```php
<?php
require __DIR__ . '/../config/app.php';
spl_autoload_register(function (string $class) {
    foreach (['core', 'models', 'controllers'] as $directory) {
        $file = __DIR__ . "/../app/$directory/$class.php";
        if (is_file($file)) {
            require_once $file;
            return;
        }
    }
});
ErrorHandler::init();
require __DIR__ . '/../config/db.php';
require __DIR__ . '/../app/helpers/functions.php';

$router = new Router();
$router->add('GET', '/', 'Product', 'index');
$router->add('GET', '/products/list', 'Product', 'index');
foreach (['GET', 'POST'] as $method) {
    $router->add($method, '/products/create', 'Product', 'form');
    $router->add($method, '/products/edit/([1-9][0-9]*)', 'Product', 'form');
}
if (is_file(__DIR__ . '/../app/api.php')) {
    require __DIR__ . '/../app/api.php';
}
if (!str_starts_with($_SERVER['REQUEST_URI'], '/api/')) {
    session_start(['cookie_httponly'=>true, 'cookie_samesite'=>'Lax']);
}
$router->dispatch($_SERVER['REQUEST_URI']);
```

</details>

<details>
<summary><code>public_html/.htaccess</code></summary>

```apache
DirectoryIndex index.php
RewriteEngine On
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule ^ index.php [L]
```

</details>

<details>
<summary><code>app/api.php</code></summary>

```php
<?php
if (parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH) === '/api/products' && $_SERVER['REQUEST_METHOD'] !== 'GET') {
    header('Allow: GET');
    header('Content-Type: application/json; charset=utf-8');
    http_response_code(405);
    echo '{"error":"Разрешён только GET"}';
    exit;
}
$router->add('GET', '/api/products', 'Api', 'products');
```

</details>

<details>
<summary><code>app/controllers/ApiController.php</code></summary>

```php
<?php
class ApiController extends Controller
{
    public function products(): void
    {
        if (isset($_GET['brand']) && !is_string($_GET['brand'])) {
            $this->json(['error'=>'Укажите один бренд'], 400);
            return;
        }
        $this->json((new Product())->getAll(field($_GET, 'brand')));
    }
}
```

</details>

<details>
<summary><code>views/errors/404.php</code></summary>

```php
<h1>Страница не найдена</h1>
<a href="/">К списку товаров</a>
```

</details>

<details>
<summary><code>views/layouts/main.php</code></summary>

```php
<!doctype html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title><?= e($title ?? 'Товары и гарантии') ?> · <?= APP_NAME ?></title>
<link rel="stylesheet" href="/assets/css/style.css">
<script defer src="/assets/js/app.js"></script>
</head>
<body>
<?php View::partial('header'); ?>
<main><?= $content ?></main>
<?php View::partial('footer'); ?>
</body>
</html>
```

</details>

<details>
<summary><code>views/partials/footer.php</code></summary>

```php
<footer>Срок гарантии указан по дату окончания включительно.</footer>
```

</details>

<details>
<summary><code>views/partials/header.php</code></summary>

```php
<header><nav><a href="/"><svg width="30" height="32" viewBox="0 0 30 32" fill="none" aria-hidden="true">
<path d="M15 2 28 9v14l-13 7-13-7V9Z M2 9l13 7 13-7M15 16v14M9 6l13 7v7" stroke="#62e6c1" stroke-width="2.3" stroke-linejoin="round"/></svg>
<?= APP_NAME ?></a><span>Магазин электроники</span></nav></header>
```

</details>

<details>
<summary><code>views/products/form.php</code></summary>

```php
<div class="editor">
<a href="/products/list">← Все товары</a>
<h1><?= e($title) ?></h1>
<section>
<form method="post">
<input type="hidden" name="csrf" value="<?= e($token) ?>">
<?php foreach ($errors as $error): ?><p role="alert"><?= e($error) ?></p><?php endforeach ?>
<label>Название товара<input name="name" required maxlength="120" value="<?= e($data['name']) ?>"></label>
<label>Бренд<input name="brand" required maxlength="60" value="<?= e($data['brand']) ?>"></label>
<div class="dates">
<label>Дата покупки<input type="date" name="purchased_on" required min="1000-01-01" max="<?= date('Y-m-d') ?>" value="<?= e($data['purchased_on']) ?>"></label>
<label>Гарантия в месяцах<input type="number" name="duration_months" min="1" max="120" required value="<?= e($data['duration_months']) ?>"></label>
</div>
<output></output>
<button>Сохранить</button> <a href="/products/list">Отмена</a>
</form>
</section>
</div>
```

</details>

<details>
<summary><code>views/products/list.php</code></summary>

```php
<div class="line"><h1>Товары и гарантии</h1>
<a class="button" href="/products/create">＋ Добавить товар</a></div>
<?php if ($notice): ?><p role="status"><?= e($notice) ?></p><?php endif ?>
<section>
<div class="line filter">
<form action="/products/list">
<label for="brand">Бренд</label>
<select id="brand" name="brand">
<option value="">Все бренды</option>
<?php foreach ($brands as $value): ?>
<option <?= $value === $brand ? 'selected' : '' ?> value="<?= e($value) ?>"><?= e($value) ?></option>
<?php endforeach ?>
</select>
<button class="secondary">Применить</button>
<?php if ($brand !== ''): ?><a href="/products/list?brand=">Сбросить</a><?php endif ?>
</form>
<span>Найдено товаров — <?= count($rows) ?></span>
</div>
<div class="scroll">
<table>
<thead><tr><th>Товар</th><th>Бренд</th><th>Покупка</th><th>Срок</th><th aria-sort="descending">Гарантия до ↓</th><th>Статус</th><th></th></tr></thead>
<tbody>
<?php foreach ($rows as $row): ?>
<tr>
<td><strong><?= e($row['name']) ?></strong></td>
<td><?= e($row['brand']) ?></td>
<td><?= date('d.m.Y', strtotime($row['purchased_on'])) ?></td>
<td><?= (int)$row['duration_months'] ?> мес.</td>
<td><?= date('d.m.Y', strtotime($row['expires_on'])) ?></td>
<td><span class="badge <?= $row['active'] ? '' : 'expired' ?>"><?= $row['active'] ? 'Действует' : 'Истекла' ?></span></td>
<td><a href="/products/edit/<?= (int)$row['id'] ?>" aria-label="Изменить <?= e($row['name']) ?>">Изменить</a></td>
</tr>
<?php endforeach ?>
<?php if (!$rows): ?><tr><td colspan="7">Товаров пока нет.</td></tr><?php endif ?>
</tbody></table>
</div></section>
```

</details>

<details>
<summary><code>public_html/assets/css/style.css</code></summary>

```css
*{box-sizing:border-box}
body{margin:0;background:#f4f6f9;color:#162338;font:15px/1.5 -apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif}
main,nav,footer{width:min(1140px,93%);margin:auto}
header{background:#122439}
nav,nav a,.line,.filter form{display:flex;align-items:center;gap:16px;flex-wrap:wrap}
nav{height:74px;color:#c7d4e4;font-size:14px}
nav a{font-size:23px;letter-spacing:-.7px;color:white;gap:10px}
nav span{padding-left:16px;border-left:1px solid #536174}
main{padding-top:46px}
.line{justify-content:space-between;margin-bottom:24px}
h1{font-size:clamp(26px,4vw,36px);letter-spacing:-1px;margin:0}
a{color:#006e64;text-decoration:none;font-weight:600}
a:hover{text-decoration:underline}
section{background:white;border:1px solid #dfe5ec;border-radius:16px;box-shadow:0 4px 14px #15233a06;overflow:hidden}
button,.button,input,select{font:inherit;border:1px solid #ccd5de;border-radius:8px;padding:10px 15px;background:white;color:inherit}
button,.button{background:#007568;color:white;font-weight:600;cursor:pointer;border-color:transparent}
.secondary{background:#e5f4f1;color:#006658}
button:hover,.button:hover{background:#005e55;color:white;text-decoration:none}
.filter{padding:22px;margin:0}
.filter form{gap:12px}
select{min-width:170px}
footer,.filter span{color:#607084;font-size:14px}
.scroll{overflow:auto}
table{width:100%;border-collapse:collapse;text-align:left;font-variant-numeric:tabular-nums}
th,td{padding:20px 16px;border-top:1px solid #e7ebf0;white-space:nowrap}
td:first-child,td:nth-child(2){white-space:normal;overflow-wrap:anywhere;min-width:120px;max-width:290px}
td:first-child,th:first-child{padding-left:24px}
th{padding-block:13px;font-size:13px;background:#f7f9fc;color:#526278}
tr:hover{background:#fafcfd}
.badge{display:inline-block;border-radius:18px;background:#def6eb;color:#096748;padding:5px 11px;font-size:13px;font-weight:600}
.badge:before{content:"";display:inline-block;width:7px;height:7px;border-radius:50%;background:currentColor;margin-right:7px}
.expired{background:#fcece6;color:#994225}
footer{padding:20px 0}
.editor{max-width:610px;margin:auto}
.editor h1{margin:18px 0}
.editor section{padding:clamp(18px,4vw,32px)}
.editor label,output{display:block;margin-bottom:20px;font-weight:600}
input:not([type=hidden]){display:block;width:100%;margin-top:7px;font-weight:400}
.dates{display:grid;grid-template-columns:1fr 1fr;gap:16px}
output,[role=status]{color:#006658;overflow-wrap:anywhere}
[role=alert]{color:#aa3417}
.editor button{margin-right:16px}
@media(max-width:600px){main{padding-top:24px}.dates{display:block}nav span{font-size:12px}.filter{padding:16px}td{padding:14px}}
```

</details>

<details>
<summary><code>public_html/assets/js/app.js</code></summary>

```js
const editor = document.querySelector('.editor form');
if (editor) {
    const {purchased_on: day, duration_months: months} = editor.elements;
    const output = editor.querySelector('output');
    function preview() {
        output.value = '';
        if (!day.validity.valid || !months.validity.valid) return;
        const date = day.valueAsDate;
        const original = date.getUTCDate();
        // Нулевой день следующего месяца — последний день целевого.
        date.setUTCMonth(date.getUTCMonth() + months.valueAsNumber + 1, 0);
        date.setUTCDate(Math.min(original, date.getUTCDate()));
        output.value = 'Гарантия до ' + date.toLocaleDateString('ru-RU', {timeZone: 'UTC'});
    }
    editor.addEventListener('input', preview);
    preview();
}
```

</details>

