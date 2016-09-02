1. Разворачиваем BX дистрибутив
2. Создаем проект в PhpStorm C:\Home\projects\mk и подгружаем файл в проект, например index.php
3. Делаем Initial commit любого файла, например index.php
4. Рассматриваем вариант с папкой /local/
5. Из облака скачать содержимое из папки /yt_all/ в /local/
6. Убрать не нужные, заменить все namespace, а именно: можно заменить YT на аббревиатуру вашего проекта, например MK. По умолчанию YT. Обратить внимание на комментарии в котором, также нужно сделать исправления YT на, например, MK.
7. В \local\php_interface\classes\Handler\ - убрать не нужные handlers, не нужно менять namespace проекта. По умолчанию namespace YT.
8. В \local\php_interface\classes\Helper\ - убрать не нужные helpers, заменить все namespace. По умолчанию namespace YT.
9. В файле \mk\local\php_interface\classes\AutoLoader.php заменить namespace с YT на аббревиатуру вашего проекта, например MK. По умолчанию namespace YT.
10. В файле \mk\local\php_interface\classes\AutoLoader.php в методе logToFile заменить название файла с логами с YTAutoLoad.log на, например, MKAutoLoad.log. По умолчанию namespace YTAutoLoad.log.
11. В файле \mk\local\php_interface\init.php заменить в \spl_autoload_register YT на MK или идентификатор вашего проекта.
12. Зайти в папку \local\php_interface\vendor\ и открыть её в git-консоле
13. Выполнить команду: git submodule add https://github.com/kulichkov-roman/YourTools.git
 
