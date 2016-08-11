1. Разворачиваем BX дистрибутив
2. Создаем проект в PhpStorm C:\Home\projects\mk и подгружаем файл в проект, например index.php
3. Делаем Initial commit любого файла, например index.php
4. Рассматриваем вариант с папкой /mk/local/
5. Из облака скачать содержимое из папки /yt_all/ в /mk/local/
6. Убрать не нужные, заменить все namespace, а именно: можно заменить YT на аббревиатуру вашего проекта, например MK. По умолчанию YT. Обратить внимание на комментарии в котором, также нужно сделать исправления YT на, например, MK.
6.1. \mk\local\php_interface\classes\Handler\ - убрать не нужные handlers, не нужно менять namespace проекта. По умолчанию namespace YT.
6.2. \mk\local\php_interface\classes\Helper\ - убрать не нужные helpers, заменить все namespace. По умолчанию namespace YT.
6.3. В файле \mk\local\php_interface\classes\AutoLoader.php заменить namespace с YT на аббревиатуру вашего проекта, например MK.
6.4. В файле \mk\local\php_interface\classes\AutoLoader.php в методе logToFile заменить название файла с логами с YTAutoLoad.log на, например, MKAutoLoad.log.
7. Зайти в папку \mk\local\php_interface\vendor\ и открыть её в git-консоле
9. Выполнить команду: git submodule add https://github.com/kulichkov-roman/YourTools.git
 
