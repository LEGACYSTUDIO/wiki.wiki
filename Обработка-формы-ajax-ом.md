.js-form-init - класс для инициализации формы для работы по AJAX

callbackSuccess - функция на успешный ответ от сервера

callbackError - функция на ошибку от сервера

Обе функции - строки с json-массивом.

Лоадер может быть, как внутри формы, так и вне.
Атрибут data-parent-loader - поиск лоадера в родительских элементах. Если не равен "Y", ищем в форме, иначе вверх по DOM-структуре. 

Поиск осуществляется пошагово по родителям. Искомым является первый найденный лоадер.

```html
<div class="wrapper">
    <form 
        class="form js-form-init" 
        data-parent-loader="Y" 
        data-callback-success='{"function":"UpdatePhoto","params":"Y"}' 
        data-callback-error='{"function":"ErrorUpdatePhoto","params":"Y"}'>
        ...
        <!-- будет найден, если data-parent-loader="N" -->
        <button>
            <div class="loader js-loader"></div>
            Отправить
        </button>
    </form>
    
    <!-- будет найден, если data-parent-loader="Y" -->
    <div class="loader js-loader"></div>    
</div>
```

Для выполнения формы из js можно выполнить следующий код

```javascript
function Наша_функция(el,e){
    var form = $(el);
    e.preventDefault();
    //Необходим для того что бы запрос формы не выполнялся 2 раза
    e.stopImmediatePropagation();
    if (isValid(form)) {
        .....
        ajax_form_handler(el, e);
        .....
    }
}
```

var fn = window[callback.function]; - вызов callback функций

data-custom-onsubmit - вызов кастомной функции onsubmit при необходимости выполнится после успешной обработки формы по AJAX

После успешной обработки формы в callback функцию возвращается объект формы и результаты обработки формы параметры fn.apply(null,form,[JSON.parse(result)]); 

```javascript
$(document).on('submit','.js-form-init',function(e){
    ajax_form_handler(this, e);
});

function ajax_form_handler(el, event){
    var form = $(el);
    var form_data = form.serialize();
    var url = form.attr('action');
    var method = form.attr('method');
    if(method === undefined) method = "POST";
    if( form.attr('data-parent-loader') == 'Y'){
        var parent = form;
        var loader = parent.find('.js-loader');
        while(loader.length == 0){
            parent = parent.parent();
            loader = parent.find('.js-loader');
        }
    }
    else {
        var loader = form.find('.js-loader');
    }
    //{"function":"UpdatePhoto","params":"Y"}
    var callbackSuccess = form.attr('data-callback-success'); 
    //{"function": "ErrorUpdatePhoto", "params": "Y"}
    var callbackError = form.attr('data-callback-error'); 
    loader.addClass('showed');
    var isAjaxBusy = false;
    $.ajax({
        url: url,
        type: method,
        data: form_data,
        success:function(result){
            var resultJS = JSON.parse(result);
            if(resultJS['status'] == 'error') callback = callbackError;
            else if(resultJS['status'] == 'ok') callback = callbackSuccess;
                
            var afterOnsubmit = form.attr('data-custom-onsubmit');
            if(afterOnsubmit!=''){
                var F = new Function (afterOnsubmit);
                F();
            }
            if(callback != '' && callback != undefined){
                callback = JSON.parse(callback);
                if(callback.function !='') {
                    var fn = window[callback.function];
                    if(typeof fn === "function") {
                        if (callback.params == 'Y') 
                            fn.apply(null,[form,JSON.parse(result)]);
                        else fn();
                    }
                }
            }
            loader.removeClass('showed');
        },
        beforeSend:function(){
            if(isAjaxBusy) return false;
            else isAjaxBusy = true;
        },
        complete:function(){
             isAjaxBusy = false;
        }
    });
    event.preventDefault();
}

```

```html
<form 
        class="form js-form-init" 
        data-callback-success='{"function":"send_form_call_back_success","params":"Y"}' 
        data-callback-error='{"function":"send_form_call_back_error","params":"Y"}'>
        ....
</form>
```
Пример реализации callback функций success
```javascript
function send_form_call_back_success(el, res) {
    //*Выполнение нашего кода после работы ajax*/
}
```
Пример реализации callback функций error
```javascript
function send_form_call_back_error(el, res) {
    /*Выполнение нашего кода после работы ajax*/
}
```

