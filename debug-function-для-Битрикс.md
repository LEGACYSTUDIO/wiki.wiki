в файле init.php
```php
/*
* По умолчанию отображается только администраторам
* $die - Прекратить выполнение после отображения debug
* $all - Показывать всем
* $hide - Скрывать
*/
function prePrint($var, $die=false, $all=false, $hide=false){

    global $USER;
    if($USER->IsAdmin()||$all){

        $bt = debug_backtrace();
        $bt = $bt[0];
        $dRoot = $_SERVER['DOCUMENT_ROOT'];
        $dRoot = str_replace("/","\\", $dRoot);
        $bt["file"] = str_replace($dRoot,"",$bt['file']);
        $dRoot = str_replace("\\","/", $dRoot);
        $bt["file"] = str_replace($dRoot,"",$bt['file']);
        ?>
        <div  <?if ($hide) {?> style="display: none;" <?}?> style='font-size:9pt; color:#000; background:#fff;border:1px dashed #000;'>
            <div style='padding:3px 5px; background:#99CCFF ; font-weight:bold;'>File:<?=$bt['file']?> [<?=$bt['line']?>]</div>
            <pre id="tester_id_tuta"><?print_r($var)?></pre>
        </div><?
    }
    if($die) die;
}
```
```php
prePrint(array())
```