[Gulp](http://gulpjs.com/)

[Как установить gulp v4](https://www.liquidlight.co.uk/blog/article/how-do-i-update-to-gulp-4/)

Gulp v4 позволяет распараллелить задачи (с условием, что они не будут пересекаться).

Для работы сборщика требуется [node.js](https://nodejs.org/en/) и пакетный менеджер npm.

Модули для gulp следует устанавливать с флагом --save-dev. В таком случае их названия запишутся в package.json в devDependencies. При установке всех плагинов можно использовать флаг --production, в таком случае все плагины из devDependencies не установятся.

Остальные библиотеки (jquery, etc.) можно установить с флагом --save, который запишет их в dependencies и позволит скачать плагины в production.

Но обращаться к jquery, который находится в node_modules не совсем разумно, так как он все равно в итоге сожмется и склеится с остальными скриптами. Поэтому лучше установить все библиотеки через bower и скопировать в директорию assets/js/vendor/.

Установка плагинов:

```bash
npm install ПЛАГИНЫ --save-dev
```

Установка плагинов из package.json

```bash
npm install
```

Установка библиотек через bower

```bash
bower install jquery
```

Плагины:
* [gulp-sass](https://www.npmjs.com/package/gulp-sass) - компилятор файлов scss
* [gulp-autoprefixer](https://www.npmjs.com/package/gulp-autoprefixer) - добавление префиксов под разные браузеры
* [gulp-livereload](https://www.npmjs.com/package/gulp-livereload) - автоматическое обновление страницы в браузере
* [gulp-clean-css](https://www.npmjs.com/package/gulp-clean-css) - минимизирует css 
* [gulp-jsmin](https://www.npmjs.com/package/gulp-jsmin) - минимизирует код js
* [gulp-concat](https://www.npmjs.com/package/gulp-concat) - склеивает файлы
* [gulp-rename](https://www.npmjs.com/package/gulp-rename) - переименовывает файлы
* [gulp-connect](https://www.npmjs.com/package/gulp-connect) - веб-сервер
* [gulp-watch](https://www.npmjs.com/package/gulp-watch) - следит за новыми файлами при watch
* [gulp-clean](https://www.npmjs.com/package/gulp-clean) - удаляет файлы и директории
* [gulp-file-include](https://www.npmjs.com/package/gulp-file-include) - шаблонизатор
* [gulp.spritesmith](https://www.npmjs.com/package/gulp.spritesmith) - генератор спрайтов
* [gulp-debug](https://www.npmjs.com/package/gulp-debug) - информация по файлам, которые отслеживает gulp
* [gulp-if-else](https://www.npmjs.com/package/gulp-if-else) - позволяет собирать, используя условия
* [gulp-changed](https://www.npmjs.com/package/gulp-changed) - исключает неизмененные файлы из watch
* [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps) - показывает реальную структуру файлов до сборки


Пример Gulpfile.js
```javascript
'use strict';

// подключение нужных плагинов для работы
var gulp = require('gulp');                      // сам сборщик
var sass = require('gulp-sass');                 // sass
var prefix = require('gulp-autoprefixer');       // префиксы -webkit, -moz, -o, -ms
var changed = require('gulp-changed');           // слежка за изменениями файлов для запуска задач

// путь к файлам, которые будут собираться
var assets = './assets/';
// путь куда все скидывается после сборки
var build = './build/';

// задача для компиляции sass, сжатия, склейки стилей, добавления префиксов
gulp.task('scss', function(){
	gulp.src(assets+'**/*.scss')
		.pipe(sass())
		.pipe(prefix())
		.pipe(changed(build+'css'))
		.pipe(gulp.dest(build+'css'))
});

gulp.task('default', ['scss'], function(){
	gulp.watch('./assets/sass/**/*.scss', function(){ gulp.start('scss') });;	
});
```