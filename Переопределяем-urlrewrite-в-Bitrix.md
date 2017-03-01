Для переопределения urlrewrite.php в Bitrix используем следующие действия.

1. Создаем нужный urlrewrite.php с правилами в папке /local/override/
2. В файле 404.php меняем 

```php
include_once($_SERVER['DOCUMENT_ROOT'].' /bitrix/modules/main/include/urlrewrite.php');
```

на

```php
include_once($_SERVER['DOCUMENT_ROOT'].'/local/override/urlrewrite.php');
```

3. Копируем файл /bitrix/modules/main/include/urlrewrite.php в /local/override/bitrix/modules/main/include/urlrewrite.php
4. Заменяем в нем
```php
if(file_exists($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php");
```
на 
```php
if(file_exists($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php");
```

Так же есть возможность объединения наших правил
```php
if(file_exists($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/local/override/urlrewrite.php");

$MYarUrlRewrite = array();
if(file_exists($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php"))
   include($_SERVER['DOCUMENT_ROOT']."/urlrewrite.php");
$arUrlRewrite = array_merge($MYarUrlRewrite, $arUrlRewrite);
```


5. Копируем файл /bitrix/urlrewrite.php в /local/override/bitrix/urlrewrite.php
6. Заменяем в нем
```php
<?
include_once($_SERVER['DOCUMENT_ROOT'].'/bitrix/modules/main/include/urlrewrite.php');
```
на
```php
<?
include_once($_SERVER['DOCUMENT_ROOT'].'/local/override/bitrix/modules/main/include/urlrewrite.php');
?>
```

7. В настройках файла .htaccess заменем строки

```
RewriteCond %{REQUEST_FILENAME} !/bitrix/urlrewrite.php$
RewriteRule ^(.*)$ /bitrix/urlrewrite.php [L]
```

на
```
RewriteCond %{REQUEST_FILENAME} !/local/override/bitrix/urlrewrite.php$
RewriteRule ^(.*)$ /local/override/bitrix/urlrewrite.php [L]
```