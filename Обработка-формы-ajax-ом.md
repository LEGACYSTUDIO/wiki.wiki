.js-form-init - класс для инициализации формы для работы по AJAX

callbackSuccess - функция на успешный ответ от сервера
callbackError - функция на ошибку от сервера

Обе функции - json-массив

Атрибут data-parent-loader - поиск лоадера в родительских элементах. Ели не равен "Y", ищем в форме.

var fn = window[callback.function]; - вызов callback функций

```javascript
$(document).on('submit','.js-form-init',function(e){
       var form_data = $(this).serialize();
       var url = $(this).attr('action');
       var method = $(this).attr('method');
       if( $(this).attr('data-parent-loader') == 'Y'){
           var parent = $(this);
           var loader = $(parent).find('.loader');
           while(loader.length == 0){
               parent = $(parent).parent();
               loader = $(parent).find('.loader');
           }
       }
       else {
           var loader = $(this).find('.loader');
       }

       var callbackSuccess = $(this).attr('data-callback-success'); //{"function":"UpdatePhoto","params":"Y"}
       var callbackError = $(this).attr('data-callback-error'); //{"function": "ErrorUpdatePhoto", "params": "Y"}
       $(loader).removeClass('hide');
       $.ajax(
           {
               url: url,
               type: method,
               data: form_data,
               success:function(result){
                  var resultJS = JSON.parse(result);
                  if(resultJS['status'] == 'error'){
                     callback = callbackError;
                  }
                    else if(resultJS['status'] == 'ok'){
                      callback = callbackSuccess;
                  }
                  if(callback != '' && callback != undefined){
                      callback = JSON.parse(callback);
                      if(callback.function !='') {
                          var fn = window[callback.function];
                          if(typeof fn === "function") {
                              if (callback.params == 'Y') {
                                  fn.apply(null,[JSON.parse(result)]);
                              }
                              else {
                                  fn();
                              }
                          }
                          
                      }
                  }
                  $(loader).addClass('hide');
               }
           }
       );
       e.preventDefault();
   });

```