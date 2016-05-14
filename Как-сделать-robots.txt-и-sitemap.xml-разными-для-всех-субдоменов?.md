1. В htaccess прописать в секции mod_rewrite.c:
<pre>RewriteRule ^robots.txt$ robots_handler.php [L]</pre>
2. Добавить файл robots_handler.php c содержимым:
<pre>
<?php
header("Content-Type:text/plain");
$_SERVER['HTTP_HOST'] = preg_replace('#[^a-z0-9\-.]+#si', '', $_SERVER['HTTP_HOST']);

$isKuhniStoreRu = false;
if(strpos($_SERVER['HTTP_HOST'], 'kuhni-store.ru') !== false)
{
    $isKuhniStoreRu = true;
}

if( !$isKuhniStoreRu )
{
    $arFile = file('robots.txt');
} else {
    $arFile = file('robots_kuhni_store_ru.txt');
}    

if($_SERVER['HTTP_HOST'] != 'kuhni-store.com' && $_SERVER['HTTP_HOST'] != 'www.kuhni-store.com') {
	$firstPart = true;
	$arFilePart1 = array();
	$arFilePart2 = array();

	foreach($arFile as $key=>$part)
	{
		if(stristr($part, 'Sitemap'))
		{
			$part = 'Sitemap: http://'.$_SERVER['HTTP_HOST'].'/sitemap_handler.php'."\n";
			$firstPart = false;
		}
		if(stristr($part, 'Host')) $firstPart = false;
		if($firstPart) $arFilePart1[] = $part;
		else $arFilePart2[] = $part;
	}
	$arFilePart1[] = 'Disallow: /about/'."\n";
	$arFilePart1[] = 'Allow: /about/contacts/$'."\n";
	$arFilePart1[] = 'Disallow: /service/'."\n";
	$arFilePart1[] = 'Disallow: /payment/'."\n";
	$arFilePart1[] = 'Disallow: /rassrochka/'."\n";
	$arFilePart1[] = 'Disallow: /customer/'."\n";

	$arFile = array_merge($arFilePart1, $arFilePart2);	
}

$file = implode('', $arFile);
if($isKuhniStoreRu)
{
    $HTTP_HOST = str_replace('.ru', '.com', $_SERVER['HTTP_HOST'] );
    $file = preg_replace('#(www.)?kuhni-store.com#si', $HTTP_HOST, $file);
}
else
{
    $file = preg_replace('#(www.)?kuhni-store.com#si', $_SERVER['HTTP_HOST'], $file);
}    

print $file;
?>
</pre>
3. Обратить внимание на $part = 'Sitemap: http://'.$_SERVER['HTTP_HOST'].'/sitemap_handler.php'."\n";
4. Через robots.txt робот будет переходить на карту сайт на sitemap_handler.php будет генерировать нужную карту согласно текущего субдомена.
5. Добавить файл sitemap_handler.php c содержимым:
<pre>
<?php
header('Content-Type: application/xml');
$_SERVER['HTTP_HOST'] = preg_replace('#[^a-z0-9\-.]+#si', '', $_SERVER['HTTP_HOST']);
$file = implode('', file('sitemap_000.xml'));
$file = preg_replace('#http://(www.)?kuhni-store.com#si', 'http://' . $_SERVER['HTTP_HOST'], $file);
print $file;
?>
</pre>