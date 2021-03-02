## Установка для разработчиков

* Apache (rewrite _mod on, for virtual host directory too: AllowOverride All )
* Одна из баз данных(https://laravel.com/docs/5.8/database))
    * MySQL >= 5.5 (по умолчанию)
    * PostgreSQL
    * MSSQL Server
* PHP >= 7.1.3 (ext-pdo, ext-curl, ext-json, ext-mbstring, ext-dom)
* Для Laravel 5.8: 
* [Composer](https://getcomposer.org/download/) = 1.10
* [Node](https://nodejs.org/en/download/) версія >= 8.10, npm >=5.6.0

[Як зрабіць свой унёсак](https://github.com/diglabby/doika/blob/develop/CONTRIBUTING.md)

[Як ставіць віджэт (кліентскую частку) Doika](Даданне-Doika-на-сайт)

## Установка 

### Linux
1. Заходим в репозиторий https://github.com/Alexeyvk/dbai.git и создаем форк
2. Добавьте содержимое репозитория fork в корень вашего сайта с помощью git clone (`git clone https://github.com/Alexeyvk/dbai.git`). Переключитесь на ветку dev, используя git checkout (например, git checkout develop)
3. Необходимо определить группу и пользователя для всех файлов модуля командой: `sudo chown -R www-data:www-data .`
4. В терминале выполните команду `sudo composer install`. Вы должны запускать из корневого каталога doika (часто встречающаяся проблема [при установке] (https://stackoverflow.com/a/49622863)).
5. В терминале запустите команду `sudo npm install`. Вы должны запустить doika из корневого каталога (вот возможное решение популярной ошибки https://stackoverflow.com/a/52658196)
6. Выполните сборку внешнего интерфейса `sudo npm run dev`
7. Подготовьте файл конфигурации. Для этого создайте копию файла .env.example в папке doika и назовите ее .env (подсказка: запустите команду `cp .env.example .env`)
8. Подготовьте пустую базу данных Mysql.
8. Добавьте свои данные в файл .env для подключения к базе данных, созданной на предыдущем шаге `DB_DATABASE = {database_name}` `DB_USERNAME = {login_login}` `DB_PASSWORD = {password}`
9. Разверните базу данных с помощью команды `php artisan migrate`.
10. Затем добавьте исходные данные с помощью команды `php artisan db: seed`.
10. Сгенерируйте ключ для laravel: перейдите в папку doika и запустите `php artisan key: generate`
11. Установленная версия должна работать на вашем локальном хосте с http: // [host-name] / doika / doika / dashboard / login.
12. Используйте данные для входа. Логин: `demo@example.com`, Пароль:`demo`

### Windows (открытый сервер)

1. Откройте настройки Open Server (min PREMIUM edition), вкладку домена, ручное управление, введите имя домена, например doika, папку домена выберите localhost
2. Откройте вкладку сервера, настройте использование переменной Path, выберите «Your Path + Win Path», установите флажок «запускать сервер в агрессивном режиме».
3. Откройте вкладку модулей, выберите Apache 7.2, PHP 7.2, MySQL 5.7, сохраните, запустите сервер.
4. Заходим в репозиторий https://github.com/diglabby/doika.git и создаем форк. Нажмите клонировать или загрузить и скопируйте адрес
5. Запускаем консоль git с Open Server (мои закладки - Git-CMD). Из консоли перейдите в папку localhost (например, cd d: \ OSPanel \ domains \ localhost {путь к папке localhost}) и клонируйте там проект с помощью git clone `` git clone https://github.com/diglabby /doika.git `)
6. Перейдите из консоли в папку doika (команда `cd doika`) и с помощью переключателя git перейдите в ветку` develop` (`git checkout develop`).
7. В терминале запустите команду `composer install`. Вам нужно запустить из корневого каталога doika
8. В терминале запустите команду `npm install`. Вам нужно запустить из корневого каталога doika
9. Выполните сборку внешнего интерфейса `npm run dev`. Вам нужно запустить из корневого каталога doika
10. Подготовьте пустую базу данных Mysql. Откройте PhpMyAdmin (127.0.0.1/openserver/phpmyadmin/index.php), создайте новую базу данных.
11. Подготовьте файл конфигурации. Для этого создайте копию файла .env.example в папке doika и назовите ее .env
12. Добавьте свои данные в файл .env для подключения к базе данных, созданной на предыдущем шаге `DB_DATABASE = {database_name}` `DB_USERNAME = root` (если не изменен)` DB_PASSWORD = `(пусто, если пароль не установлен)
13. Разверните базу данных с помощью команды `php artisan migrate`. Вам нужно запустить из корневого каталога doika
14. Затем добавьте исходные данные с помощью команды `php artisan db: seed`. Вам нужно запустить из корневого каталога doika
15. Сгенерируйте ключ для laravel с помощью команды `php artisan key: generate`. Вам нужно запустить из корневого каталога doika
16. Установленная версия должна работать на вашем локальном хосте с http: // [имя-хоста] / doika / doika / dashboard / login.
17. Используйте данные для входа. Логин: `demo @ example.com`, Пароль:` demo`
