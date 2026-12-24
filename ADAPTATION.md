# Как переделать магазин электроники под любой из 30 вариантов

Эта инструкция рассчитана на готовый проект № 25. Общий запуск и настройка XAMPP описаны в [INSTRUCTIONS.md](INSTRUCTIONS.md). Ниже разобраны изменения, которые зависят от варианта. Сквозной пример — № 1 «Автошкола».

**Сначала решите, что означает одна строка в списке.** Именно её ID должен попасть в ссылку «Изменить». У одного инструктора бывает много учеников, поэтому в списке учеников нужен ID ученика. У одного самоката бывает много поездок, поэтому для редактирования поездки понадобится ID поездки.

## 1. Выберите строку из таблицы

В таблице приведены возможные схемы. Стрелка указывает от внешнего ключа к родительской таблице. У каждой таблицы подразумевается первичный ключ `id`. Названия полей, тарифы, коэффициенты и способы округления ниже предложены для учебного примера. Если экзаменатор дал конкретные значения, используйте их.

| № и вариант | Таблицы и связь | Что считать | Условие фильтра |
|---|---|---|---|
| 1. Автошкола | `students.instructor_id → instructors` | `GREATEST(planned_hours - driven_hours, 0)` для знаковых чисел | Категория прав `category = ?` |
| 2. Ветклиника | `pets.owner_id → owners` | Приём по весу `base_fee + weight_kg * rate_per_kg` | Вид животного `species = ?` |
| 3. Фитнес-клуб | `memberships.client_id → clients` | `GREATEST(DATEDIFF(ends_on, CURDATE()), 0)` дней. В последний день остаётся 0 | Активные клиенты имеют абонемент с `CURDATE() BETWEEN starts_on AND ends_on` |
| 4. Магазин книг | `books.author_id → authors` | Сумма скидки `ROUND(price * qty * IF(qty >= 3, 0.10, 0), 2)`. Количество вводят при расчёте | Год издания `published_year = ?` |
| 5. Аренда самокатов | `rides.scooter_id → scooters` | `CEIL(TIMESTAMPDIFF(SECOND, started_at, ended_at) / 60) * rate_per_minute` | Статус самоката `scooters.status = ?` |
| 6. Служба доставки | `orders.courier_id → couriers` | Среднее `AVG(rating)` по всем оценённым заказам курьера | Заказы `orders.status = 'В пути'` |
| 7. Бронирование отелей | `rooms`, `guests`, связь через `bookings(room_id, guest_id)` | `DATEDIFF(check_out, check_in) * nightly_rate * season_factor` | Свободные номера без пересекающейся брони на выбранные даты |
| 8. Каталог курсов | `courses`, `students`, связь через `enrollments(course_id, student_id)` | `ROUND(100 * completed_lessons / NULLIF(total_lessons, 0), 1)` для записи на курс | Уровень курса `courses.level = ?` |
| 9. Киноафиша | `screenings.film_id → films` | Возраст на дату сеанса `TIMESTAMPDIFF(YEAR, birth_date, DATE(starts_at))`. Сравните с `min_age` | Дата сеанса `DATE(starts_at) = ?` |
| 10. Учёт склада | `products.supplier_id → suppliers` | Признак заказа `stock < min_stock`, число таких товаров `SUM(stock < min_stock)` | Категория `category = ?` |
| 11. Стоматология | `patients`, `services`, строки чека `visit_items(patient_id, service_id, receipt_id, visited_on, qty, unit_price)` | `SUM(qty * unit_price)` по чеку | Последний визит пациента через `HAVING MAX(visited_on) = ?` при группировке по пациенту |
| 12. Турагентство | `tours`, `clients`, связь через `bookings(tour_id, client_id)` | `base_price + days * meal_rate`, надбавку выберите по типу питания | Страна тура `country = ?` |
| 13. Библиотека | `books`, `readers`, выдачи `loans(book_id, reader_id)` | `GREATEST(DATEDIFF(COALESCE(returned_on, CURDATE()), due_on), 0) * daily_fine` | Для экземпляра нет выдачи с `returned_on IS NULL` |
| 14. Автосервис | `work_orders.car_id → cars` | `ROUND(norm_hours * hourly_rate, 2)` | Марка автомобиля `cars.make = ?` |
| 15. Салон красоты | `clients`, `masters`, посещения `visits(client_id, master_id, amount)` | Например, `FLOOR(amount / 100)` баллов за визит | Специализация `masters.specialty = ?` |
| 16. Жилкомплекс | `residents.apartment_id → apartments` | Долг квартиры `GREATEST(charged - paid, 0)`. Суммы храните у квартиры | Количество комнат `room_count = ?` |
| 17. Кадровое агентство | `applicants`, `vacancies`. Для учебной версии храните навыки списками у обеих сущностей | Процент совпадения уникальных навыков кандидата с требованиями вакансии, см. раздел 3 | Минимальная зарплата `vacancies.salary >= ?` |
| 18. Сервис объявлений | `ads.category_id → categories` | `vip_days * daily_rate`, без VIP — 0 | Дата публикации `DATE(published_at) = ?` |
| 19. Музыкальная школа | `students.teacher_id → teachers` | `base_rate * level_factor`, коэффициент выберите по уровню ученика | Инструмент `instrument = ?` |
| 20. Прокат техники | `equipment.client_id → clients`, для свободной техники допустим NULL | Например, `ROUND(replacement_cost * 0.20, 2)` залога | `equipment.status = 'Свободна'` |
| 21. Языковая школа | `students.group_id → study_groups` | `AVG(score)` по группе. Для отсутствующей оценки используйте NULL | Язык группы `language = ?` |
| 22. Клининг | `orders.cleaner_id → cleaners` | Площадь `length_m * width_m`, цена `area_m2 * rate_per_m2` | Тип уборки `cleaning_type = ?` |
| 23. Фотостудия | `bookings.hall_id → halls` | `ROUND(TIMESTAMPDIFF(SECOND, starts_at, ends_at) * hourly_rate / 3600, 2)` | Вместимость зала `capacity >= ?` |
| 24. Сервис такси | `rides.driver_id → drivers` | `ROUND(fare * commission_percent / 100, 2)` | Тариф поездки `tariff = ?` |
| 25. Магазин электроники | `warranties.product_id → products`, ключ уникален | `DATE_ADD(purchased_on, INTERVAL duration_months MONTH)` | Бренд `brand = ?` |
| 26. Бухгалтерия | `salaries.employee_id → employees` | Учебная модель с заданной ставкой. НДФЛ = округлённое произведение базы и ставки в процентах / 100. На руки = начислено минус НДФЛ | Отдел сотрудника `department = ?` |
| 27. ПВЗ | `parcels.client_id → clients` | `DATEDIFF(COALESCE(issued_on, CURDATE()), arrived_on)` дней хранения | `parcels.status = 'Ожидает выдачи'` |
| 28. Антикафе | `receipts.guest_id → guests` | Минуты с округлением вверх, как в № 5, умноженные на цену минуты | Время начала визита `TIME(entered_at) BETWEEN ? AND ?` |
| 29. Коворкинг | `places`, `residents`, связь через `bookings(place_id, resident_id)` | Для переговорки часы брони × ставка места, как в № 23 | Тип места `places.place_type = ?` |
| 30. Сервис опросов | `answers.poll_id → polls`, строка — один ответ с полем `choice` | Число голосов за вариант / все голоса в том же опросе × 100 | Дата создания опроса `DATE(polls.created_at) = ?` |

**Что уточнить до работы.** Для № 4 решите, учитываются ли разные книги в одной покупке. Если да, считайте порог по сумме количеств всех позиций. Для № 7 выберите правило для брони на границе сезонов. Для № 26 ставка в примере — входной параметр учебной задачи. Для № 28 при интервале через полночь используйте `TIME(entered_at) >= ? OR TIME(entered_at) <= ?` в скобках.

## 2. Порядок изменений в проекте

Работайте в копии папки проекта с отдельной пустой БД. Сначала проверьте, что `config/db.php` и переменная окружения `DB_NAME` указывают на нужную базу. Внешняя переменная имеет приоритет. Не запускайте новый дамп в базе электроники.

| Шаг | Файл | Действие |
|---|---|---|
| 1 | `sql/create.sql`, `sql/dump.sql`, `config/db.example.php`, `config/db.php` | Замените имя БД, опишите схему, добавьте строки с разными значениями фильтра и граничный случай расчёта. В образце не храните пароль |
| 2 | `sql_dump.sql` | Запишите отдельный сводный запрос с JOIN, GROUP BY и HAVING. Выполните в phpMyAdmin |
| 3 | `app/models/Product.php` | Переименуйте файл и класс. Обновите $table, общий SELECT, getAll, getById, create, update, запрос справочника и вычисления |
| 4 | `app/controllers/ProductController.php` | Обновите класс, модель, параметры GET, сессию, POST, валидацию, данные представлений и адрес редиректа |
| 5 | `public_html/index.php` | Исправьте корневой маршрут, список, создание и редактирование. Сохраните автозагрузку и запуск сессии |
| 6 | `app/api.php`, `app/controllers/ApiController.php` | Замените путь в проверке метода и при регистрации маршрута. Обновите действие, модель и проверку параметра |
| 7 | `views/products/list.php`, `views/products/form.php` | Переименуйте папку, замените пути, поля, заголовки, фильтр, единицы и результат |
| 8 | `config/app.php`, `views/layouts/main.php`, `views/partials/header.php`, `views/partials/footer.php` | Обновите название, заголовок вкладки, описание и подпись внизу |
| 9 | `public_html/assets/js/app.js` | Замените предпросмотр даты или уберите подключение скрипта из main.php. Старый скрипт обращается к удалённым полям |
| 10 | `README.md` | Запишите имя базы, маршруты, формулу, принятые допущения и пример проверки |

Обычно можно оставить `app/core/`, `app/helpers/functions.php`, `.htaccess` и базовый CSS. Сохраните обработку ошибок, PDO, CSRF, функцию экранирования e и функцию высшего порядка processRows. Убедитесь, что метод getAll можно вызывать без аргументов, как в базовом Model.

## 3. Как выбрать связь, запрос и фильтр

- **Один к одному.** В № 25 две записи сохраняются вместе. Подходит транзакция с двумя запросами и UNIQUE на внешнем ключе.
- **Один ко многим.** В № 1 инструктор существует заранее. В форме ученика выберите его из списка. Сохраняйте только ученика с instructor_id. Не копируйте UNIQUE на instructor_id, иначе второму ученику нельзя будет выбрать того же инструктора.
- **Многие ко многим.** Если одному гостю доступны разные номера, а у номера бывают разные гости, добавьте связующую таблицу с датами. Если в условии допускаются строго две таблицы, уточните, какую историю нужно хранить. Для упрощённого учёта текущего состояния можно хранить у номера nullable guest_id и даты одной брони. Такая схема не хранит несколько будущих броней.
- **Пустые связи.** Для списка всех самокатов, включая ещё не использованные, выбирайте из scooters. Для списка поездок начинайте с rides. LEFT JOIN сохраняет родительские записи без дочерних, но может повторить родителя. Для проверки наличия связанных записей удобен EXISTS.
- **Фильтр.** Для категории используйте select и точное равенство, для числа — input type="number" и нужный знак сравнения, для даты — input type="date". Для переключателя «Только свободные» передавайте 1 при включении и пустую строку при сбросе. Иначе при отсутствии параметра восстановится старое значение сессии.
- **Валидация.** Привязывайте значения через prepare и execute. Имена колонок и операции задавайте в коде. Проверяйте нулевые значения через строгое сравнение с false. Для денег используйте DECIMAL, для целых часов — INT, для дробных — DECIMAL. Проверяйте, что конец интервала позже начала. При нулевом знаменателе покажите «Нет данных».

### Частые затруднения

**№ 6.** Оценку курьера вычислите до фильтрации заказов. Иначе в выборке останутся только заказы в пути, у которых ещё нет оценки.

```sql
SELECT o.id, c.name, r.avg_rating
FROM orders o
JOIN couriers c ON c.id = o.courier_id
LEFT JOIN (
    SELECT courier_id, ROUND(AVG(rating), 2) AS avg_rating
    FROM orders GROUP BY courier_id
) r ON r.courier_id = c.id
WHERE o.status = 'В пути';
```

**№ 7.** Для поиска свободных номеров передайте в execute сначала дату выезда, затем дату заезда. Выезд и следующий заезд в один день разрешены. В примере все записи брони действующие.

```sql
SELECT r.* FROM rooms r
WHERE NOT EXISTS (
    SELECT 1 FROM bookings b
    WHERE b.room_id = r.id AND b.check_in < ? AND b.check_out > ?
);
```

**№ 17.** Сопоставьте навыки выбранного кандидата с каждой вакансией. Работайте с целыми названиями навыков. Для требований «PHP, SQL» и навыков «php, CSS, PHP» получится 50%.

```php
function skills(string $text): array
{
    $items = array_map('trim', explode(',', mb_strtolower($text, 'UTF-8')));
    return array_unique(array_filter($items, fn($item) => $item !== ''));
}
$required = skills($row['required_skills']);
$known = skills($candidate['skills']);
$percent = $required
    ? round(100 * count(array_intersect($required, $known)) / count($required), 1)
    : null;
```

**№ 30.** В знаменателе учитывайте только ответы текущего опроса. Для опросов без ответов выведите отдельную подпись. Ниже запрос для выбранной даты, где параметр передаёт PDO.

```sql
SELECT p.id, a.choice, COUNT(*) AS votes,
       ROUND(100 * COUNT(*) / NULLIF(t.total, 0), 1) AS percent_votes
FROM polls p
JOIN answers a ON a.poll_id = p.id
JOIN (SELECT poll_id, COUNT(*) AS total FROM answers GROUP BY poll_id) t
  ON t.poll_id = p.id
WHERE DATE(p.created_at) = ?
GROUP BY p.id, a.choice, t.total;
```

## 4. Сквозной пример № 1 · Автошкола

В примере часы целые. После выполнения плана разрешены дополнительные занятия, поэтому остаток ограничен снизу нулём. Один ученик закреплён за одним инструктором.

| Было в магазине | Станет в автошколе |
|---|---|
| Product.php, ProductController.php | Student.php, StudentController.php |
| products, warranties | students, instructors |
| product_id в гарантии | instructor_id у ученика |
| brand, brands() | category, categories() |
| purchased_on, duration_months | planned_hours, driven_hours |
| expires_on, active | remaining_hours, completed |
| views/products, /products, /api/products | views/students, /students, /api/students |

### 4.1. Создайте и заполните базу

В `sql/create.sql` сохраните и один раз выполните на локальном сервере команду создания базы. На хостинге выберите выданную пустую БД.

```sql
CREATE DATABASE driving_exam CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Выберите driving_exam в phpMyAdmin. Содержимое следующего блока сохраните в `sql/dump.sql` и импортируйте. Укажите driving_exam в настройках подключения.

```sql
CREATE TABLE instructors (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(120) NOT NULL
) ENGINE=InnoDB;

CREATE TABLE students (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(120) NOT NULL,
    category VARCHAR(8) NOT NULL,
    planned_hours INT NOT NULL CHECK (planned_hours > 0),
    driven_hours INT NOT NULL CHECK (driven_hours >= 0),
    instructor_id INT UNSIGNED NOT NULL,
    INDEX (category),
    FOREIGN KEY (instructor_id) REFERENCES instructors(id)
) ENGINE=InnoDB;

INSERT INTO instructors (id, name) VALUES (1, 'Ирина Волкова'), (2, 'Павел Орлов');
INSERT INTO students (name, category, planned_hours, driven_hours, instructor_id)
VALUES ('Анна', 'B', 56, 20, 1), ('Олег', 'B', 56, 56, 1), ('Лев', 'A', 18, 19, 2);
```

В корне проекта замените содержимое `sql_dump.sql`. Выполните запрос отдельно во вкладке SQL.

```sql
SELECT i.id, i.name, COUNT(s.id) AS student_count,
       SUM(GREATEST(s.planned_hours - s.driven_hours, 0)) AS remaining_total
FROM instructors i
JOIN students s ON s.instructor_id = i.id
GROUP BY i.id, i.name
HAVING COUNT(s.id) >= 2
ORDER BY remaining_total DESC;
```

До добавления новых данных ожидается одна строка — Ирина Волкова, 2 ученика, 36 оставшихся часов. Сначала ограничиваем остаток каждого ученика нулём, затем суммируем. Лишнее занятие одного ученика не уменьшает план другого.

### 4.2. Замените модель

Создайте `app/models/Student.php` вместо Product.php. Здесь достаточно одного INSERT или UPDATE, поскольку инструктор уже существует.

```php
<?php
class Student extends Model
{
    protected string $table = 'students';
    private const SELECT = 'SELECT s.*, i.name AS instructor_name,
        GREATEST(s.planned_hours - s.driven_hours, 0) AS remaining_hours
        FROM students s JOIN instructors i ON i.id = s.instructor_id';

    public function getAll(string $category = ''): array
    {
        $where = $category === '' ? '' : ' WHERE s.category = ?';
        $stmt = $this->db->prepare(self::SELECT . $where . ' ORDER BY remaining_hours DESC, s.id');
        $stmt->execute($category === '' ? [] : [$category]);
        return processRows($stmt->fetchAll(), static function (array $row): array {
            $row['completed'] = (int)$row['remaining_hours'] === 0;
            return $row;
        });
    }

    public function getById(int $id): ?array
    {
        $stmt = $this->db->prepare(self::SELECT . ' WHERE s.id = ?');
        $stmt->execute([$id]);
        return $stmt->fetch() ?: null;
    }

    public function categories(): array
    {
        return ['A', 'B', 'C'];
    }

    public function instructors(): array
    {
        return $this->db->query('SELECT id, name FROM instructors ORDER BY name')->fetchAll();
    }

    private function values(array $data): array
    {
        return [$data['name'], $data['category'], $data['planned_hours'],
                $data['driven_hours'], $data['instructor_id']];
    }

    public function create(array $data): int
    {
        $sql = 'INSERT INTO students (name, category, planned_hours, driven_hours, instructor_id)
                VALUES (?, ?, ?, ?, ?)';
        $this->db->prepare($sql)->execute($this->values($data));
        return (int)$this->db->lastInsertId();
    }

    public function update(int $id, array $data): void
    {
        $sql = 'UPDATE students SET name=?, category=?, planned_hours=?, driven_hours=?,
                instructor_id=? WHERE id=?';
        $this->db->prepare($sql)->execute([...$this->values($data), $id]);
    }
}
```

### 4.3. Адаптируйте контроллер

Переименуйте файл и класс в StudentController. В обоих методах создавайте `new Student()`. Ниже фрагменты для замены внутри существующих методов. Оставьте проверку ID, 404, генерацию и сравнение CSRF-токена, обработку 422, вызовы create и update.

В index после создания модели замените остальную часть метода.

```php
$categories = $model->categories();
$category = isset($_GET['category'])
    ? field($_GET, 'category') : ($_SESSION['category'] ?? '');
if (!in_array($category, $categories, true)) {
    $category = '';
}
$_SESSION['category'] = $category;
$rows = $model->getAll($category);
$notice = $_SESSION['notice'] ?? '';
unset($_SESSION['notice']);
View::render('students/list', compact('rows', 'categories', 'category', 'notice'));
```

В form после определения $id замените присваивание $data. Следующую за ним проверку отсутствующей записи сохраните.

```php
$categories = $model->categories();
$instructors = $model->instructors();
$data = $id === null
    ? ['name'=>'', 'category'=>($_SESSION['category'] ?? '') ?: 'B',
       'planned_hours'=>56, 'driven_hours'=>0, 'instructor_id'=>'']
    : ($id ? $model->getById($id) : null);
```

Между успешной проверкой CSRF и `if (!$errors)` замените весь старый блок чтения и проверки полей.

```php
foreach (['name','category','planned_hours','driven_hours','instructor_id'] as $key) {
    $data[$key] = field($_POST, $key);
}
if ($data['name'] === '' || !mb_check_encoding($data['name'], 'UTF-8')
    || mb_strlen($data['name'], 'UTF-8') > 120) {
    $errors[] = 'Введите имя длиной до 120 символов.';
}
if (!in_array($data['category'], $categories, true)) {
    $errors[] = 'Выберите категорию.';
}
foreach (['planned_hours'=>1, 'driven_hours'=>0] as $key=>$min) {
    $options = ['options'=>['min_range'=>$min, 'max_range'=>10000]];
    if (filter_var($data[$key], FILTER_VALIDATE_INT, $options) === false) {
        $errors[] = "Проверьте часы. Допустимы целые числа от $min до 10000.";
    }
}
if (!in_array($data['instructor_id'], array_map('strval', array_column($instructors, 'id')), true)) {
    $errors[] = 'Выберите инструктора из списка.';
}
```

В блоке успеха замените сброс brand на `unset($_SESSION['category']);` и адрес на `/students/list`. В конце form обновите заголовок и передайте справочники в шаблон.

```php
$title = $id ? 'Редактирование ученика' : 'Новый ученик';
View::render('students/form', compact('data','errors','title','token','categories','instructors'));
```

### 4.4. Измените маршруты и API

В `public_html/index.php` замените участок от создания Router до условного подключения app/api.php. Само подключение, запуск сессии и dispatch оставьте. Роутер дописывает Controller к имени Student автоматически.

```php
$router = new Router();
$router->add('GET', '/', 'Student', 'index');
$router->add('GET', '/students/list', 'Student', 'index');
foreach (['GET', 'POST'] as $method) {
    $router->add($method, '/students/create', 'Student', 'form');
    $router->add($method, '/students/edit/([1-9][0-9]*)', 'Student', 'form');
}
```

В `app/api.php` замените оба вхождения `/api/products` на `/api/students`, а имя действия в последней строке на `students`. Сохраните ответ 405 для методов кроме GET. В ApiController вместо метода products вставьте следующий метод.

```php
public function students(): void
{
    $model = new Student();
    $category = field($_GET, 'category');
    if ((isset($_GET['category']) && !is_string($_GET['category']))
        || ($category !== '' && !in_array($category, $model->categories(), true))) {
        $this->json(['error'=>'Укажите одну допустимую категорию'], 400);
        return;
    }
    $this->json($model->getAll($category));
}
```

### 4.5. Переделайте шаблоны

Переименуйте `views/products` в `views/students`. Обновите пути в обоих шаблонах. В list.php замените $brands на $categories, $brand на $category, имя поля и параметр сброса на category. Адрес сброса — `/students/list?category=`. Оставьте сообщение об успешной записи. Измените заголовки таблицы и содержимое цикла foreach.

```php
<tr>
    <td><?= e($row['name']) ?></td>
    <td><?= e($row['instructor_name']) ?></td>
    <td><?= e($row['category']) ?></td>
    <td><?= (int)$row['driven_hours'] ?> из <?= (int)$row['planned_hours'] ?></td>
    <td><?= (int)$row['remaining_hours'] ?> ч.</td>
    <td><?= $row['completed'] ? 'План выполнен' : 'Идёт обучение' ?></td>
    <td><a href="/students/edit/<?= (int)$row['id'] ?>">Изменить</a></td>
</tr>
```

В form.php сохраните форму POST, скрытый csrf, вывод ошибок и кнопки. Замените старые поля от названия товара до output включительно. В layout уберите подключение старого app.js, пока не подготовите новый предпросмотр.

```php
<label>Имя ученика<input name="name" required maxlength="120" value="<?= e($data['name']) ?>"></label>
<label>Категория
<select name="category" required>
    <?php foreach ($categories as $value): ?>
    <option value="<?= e($value) ?>" <?= $value === $data['category'] ? 'selected' : '' ?>><?= e($value) ?></option>
    <?php endforeach ?>
</select></label>
<label>Инструктор
<select name="instructor_id" required>
    <option value="">Выберите инструктора</option>
    <?php foreach ($instructors as $person): ?>
    <option value="<?= (int)$person['id'] ?>" <?= (string)$person['id'] === (string)$data['instructor_id'] ? 'selected' : '' ?>>
        <?= e($person['name']) ?>
    </option>
    <?php endforeach ?>
</select></label>
<label>План, ч.<input type="number" min="1" max="10000" name="planned_hours" required value="<?= (int)$data['planned_hours'] ?>"></label>
<label>Пройдено, ч.<input type="number" min="0" max="10000" name="driven_hours" required value="<?= (int)$data['driven_hours'] ?>"></label>
```

## 5. Проверка перед сдачей

Из корня **копии** проекта проверьте PHP и поищите оставшиеся названия магазина. Просмотрите совпадения вручную. Например, для склада слово products уместно.

```bash
X=/Applications/XAMPP/xamppfiles/bin
find app config views public_html -name '*.php' -exec "$X/php" -l {} \;
grep -RniE 'product|warrant|brand|purchased_on|duration_months|expires_on|гаранти|электроник|товар' app views public_html sql sql_dump.sql
"$X/php" -S 127.0.0.1:8080 -t public_html
```

Во втором терминале проверьте API. Для своего варианта подставьте его путь и параметр.

```bash
curl -i 'http://127.0.0.1:8080/api/students?category=B'
curl -i 'http://127.0.0.1:8080/api/students?category=Z'
curl -i -X POST 'http://127.0.0.1:8080/api/students'
```

| Проверка для автошколы | Ожидаемый результат |
|---|---|
| Открыть /students/list после импорта | Анна — 36 ч., Олег и Лев — 0 ч. |
| Выбрать B и снова открыть адрес без параметров | Видны Анна и Олег, выбор сохранён в сессии |
| Нажать «Сбросить» | Снова видны три ученика |
| Выполнить три запроса curl до изменения данных | 200 и две записи, 400 для Z, 405 для POST |
| Добавить ученика с планом 10 и пройденными 0 | Остаток 10 ч., ноль принят |
| Изменить число пройденных часов на 4 и обновить страницу | Остаток 6 ч., ID не изменился, дубликата нет |
| Посмотреть таблицу instructors | Добавление ученика не создало нового инструктора |

**Что объяснить на защите.** Назовите основную сущность и внешний ключ. Покажите одну запись до и после изменения, рассчитайте результат вручную и сравните с JSON. Затем покажите фильтр, сохранение выбора, сводный запрос и объясните отличие фильтра строк WHERE от фильтра групп HAVING.

Для задания 6 используйте [TASK6.md](TASK6.md). Если файлы API остались на прежних местах, команды добавления файлов сохраняются. В сообщениях коммитов и примерах запросов укажите свою предметную область и маршрут.
