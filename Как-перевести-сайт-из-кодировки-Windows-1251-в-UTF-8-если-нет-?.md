Если вкратце, то нужно сделать следующее:
1. в .htaccess (в корне сайта) написать:
<pre>php_value mbstring.func_overload 2
php_value mbstring.internal_encoding UTF-8</pre>
2. в /bitrix/php_interface/dbconn.php дописать:
define("BX_UTF", true);
3. Сбросить весь кеш.
4. Выйти и зайти на сайт чтобы обновить данные сессии.
5. Скачать и запустит скрипт www.1c-bitrix.ru/download/files/scripts/convert_utf8.php для перекодировки БД и всех файлов (в т.ч. административного раздела - они тоже в кодировке Windows-1251). Будьте осторожны - не на каждом хостинге он отрабатывает правильно. Иногда он перекодирует не все файлы и приходится их "вылавливать" по одному. Рекомендую сделать бекап всех файлов перед началом работы скрипта. Если он отработает неправильно, воспользоваться командой для перекодирования php-файлов:
<pre>find . -name '*.php' | while read i; do iconv -f  WINDOWS-1251 -t UTF-8 "$i" \
            >tmp; mv tmp "$i"; done</pre>
(после этого потребуется вручную удалить кеш - /bitrix/managed_cache!)

6. В файле /bitrix/php_interface/after_connect.php
строку `$DB->Query("SET NAMES 'cp1251'");` заменить на `$DB->Query("SET NAMES 'utf8'");`

7. В файле /bitrix/php_interface/after_connect_d7.php
строку `$connection->queryExecute("SET NAMES 'cp1251'");` заменить на `$connection->queryExecute("SET NAMES 'utf8'");`

8. Зайти в административный раздел сайта в "Настройки"-"Настройки продукта"-"Языки интерфейса"-"Russian" (www.example.com/bitrix/admin/lang_edit.php?lang=ru&LID=ru) и изменить кодировку с windows-1251 на utf8
изменить кодировку сайта с Windows-1251 на UTF-8 в "Настройки"-"Настройки продукта"-"Сайты"-"Список сайтов"-(идентификатор сайта).

Подробно это описано в посте Дениса Шаромова: dev.1c-bitrix.ru/community/blogs/howto/1466.php
Оригинал статьи: http://ip-suvorov.livejournal.com/2717.html

[UPD|27.12.2016] Для файлов также можно воспользоватся вариантом
<pre>find . -type f \( -name '*.php' -or -name '*.js' -or -name '*.html' -or -name '*.css' \) -exec enca -x utf8 {} \;</pre>
Еще полезная утилита dos2unix, конвертирует файл из Win-конца строки в Unix-формат.
