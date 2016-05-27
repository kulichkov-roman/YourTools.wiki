1. Прописать в init.php или config.php (YourTools)
<pre>
    \Bitrix\Main\Loader::includeModule("itconstruct.resizer");
</pre>
2. Установить модуль с marketplace 
<pre>
    http://example.com/bitrix/admin/update_system_partner.php?addmodule=itconstruct.resizer
</pre>
3. Паттерны для перерезатора
<pre>
itc\Resizer::addPreset('sliderMain', array(
		'mode' => 'crop',
		'width' => '1920',
		'height' => '620',
		'type' => 'jpg'
	)
);
</pre>

4. Вызов 
<pre>
$arResult["DETAIL_PICTURE"]["SRC"] = itc\Resizer::get(NO_PHOTO_NEWS_ID, 'newsDetail');
</pre>

