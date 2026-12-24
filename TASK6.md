# Задание 6. Команды для самостоятельного выполнения

Команды рассчитаны на Bash или Zsh и новый репозиторий. API уже написан. Чтобы показать его добавление отдельным коммитом, исключите оба его файла из первого коммита. Точка входа подключает маршруты API только при наличии app/api.php, поэтому базовая версия работает самостоятельно.

## 1. Создайте основную ветку

```bash
cd "/Volumes/Second SSD/danya/exam"
git init -b main
printf '%s\n' '/logs/' '/config/db.php' '/uploads/*' '!/uploads/.gitkeep' '.DS_Store' '*.zip' > .gitignore
git check-ignore -v logs/error.log config/db.php
git add . ':!app/api.php' ':!app/controllers/ApiController.php'
git status --short
git commit -m "Добавить учёт товаров и гарантий, фильтр и формы"
```

Проверьте перед коммитом, что оба файла API помечены как ?? и config/db.php не попал в индекс. При запросе имени и почты задайте их через git config user.name и git config user.email и повторите коммит.

## 2. Добавьте API в отдельной ветке

```bash
git switch -c feature/api
git add app/api.php app/controllers/ApiController.php
git diff --cached --stat
git commit -m "Добавить GET /api/products с фильтром по бренду и проверкой метода"
```

## 3. Слейте ветки и покажите историю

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

## 4. Проверьте обработчик из терминала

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
