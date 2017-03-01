Для переопределения urlrewrite.php в Bitrix используем следующие действия.

1. Создаем нужный urlrewrite.php с правилами в папке /local/override/
2. В файле 404.php меняем 

`include_once($_SERVER['DOCUMENT_ROOT'].' /bitrix/modules/main/include/urlrewrite.php');`

на

`include_once($_SERVER['DOCUMENT_ROOT'].'/local/override/urlrewrite.php');`

3. Копируем файл /bitrix/modules/main/include/urlrewrite.php в /local/override/bitrix/modules/main/include/urlrewrite.php
4. Заменяем в нем
`if(file_exists($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php");`
на 
`if(file_exists($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php");`


Так же есть возможность объединения наших правил
`if(file_exists($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php");

$MYarUrlRewrite = array();
if(file_exists($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php");
$arUrlRewrite = array_merge($MYarUrlRewrite, $arUrlRewrite);`

