$(document).on('submit','.form-js-init',function(e){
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

       var callback = $(this).attr('data-callback'); //{"function":"UpdatePhoto","params":"Y"}
       $(loader).removeClass('hide');
       $.ajax(
           {
               url: url,
               type: method,
               data: form_data,
               success:function(result){
                   var resultJS = JSON.parse(result);
                   if(resultJS['OK'] == 'N')
                       alert('error');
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