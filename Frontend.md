# CSS
Соглашение по именованию CSS-селекторов основывается на методологии [БЭМ](https://ru.bem.info/).

Элементы отделяются от блоков двумя подчеркиваниями __

Модификаторы отделяются от элементов двумя дефисами --
```html
<div class="block__element--modifier>...</div>
```

Все js-скрипты подключаются перед закрывающим тегом `</body>`.

# Сетка
В качестве сетки используется библиотека [Gridlex](http://gridlex.devlint.fr/), основанная на Flexbox.

Сетка Twitter Bootstrap не приветствуется из-за нагроможденной и избыточной структуры.

# Препроцессор CSS
[SASS](http://sass-lang.com/)

# Структура проекта
``` ruby
project/
+--assets/               # файлы проекта до сборки
   +--img/               # изображения до сжатия
   +--fonts/             # шрифты
   +--sass/              # sass
   ¦  +--base/           
   ¦  ¦  +--components/  # блоки sass, библиотеки
   ¦  ¦  +--mixins/      # миксины sass
   ¦  +--variables.scss  # переменные sass
   ¦  +--main.scss       # @include components, vendor
   +--js/                # js
   ¦  +--base/
   ¦  ¦  +--vendor/      # e.g. JQuery
   ¦  ¦  +--components/  # прочие плагины
   ¦  +--custom.js
   +--svg/
   +--pages/             # html
      +--/blocks         # повторяющиеся блоки (header, footer, ...)
+--build/                # файлы проекта после сборки
   +--css/               
   ¦  +--styles.min.css  # минимизированный css
   +--js/
   ¦  +--custom.min.js   # минимизированный js
   +--img/
   ¦  +--svg/            # цельный файл svg
   +--fonts/             # шрифты
   +--index.html         # index.html
   +--...                # тут же остальные html файлы после сборки
+--gulpfile.js           
+--package.json
+--.gitignore            # ignore node_modules | ignore build
```

# Сборщик
[Gulp](http://gulpjs.com/)

Для работы сборщика требуется [node.js](https://nodejs.org/en/) и пакетный менеджер npm.

Установка плагинов:

```bash
npm install ПЛАГИНЫ --save-dev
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
* [gulp-watch](https://www.npmjs.com/package/gulp-watch) - слежение за изменениями файлов
* [gulp-clean](https://www.npmjs.com/package/gulp-clean) - удаляет файлы и директории
* [gulp-file-include](https://www.npmjs.com/package/gulp-file-include) - шаблонизатор
* [gulp.spritesmith](https://www.npmjs.com/package/gulp.spritesmith) - генератор спрайтов


Пример Gulpfile.js
```javascript
'use strict';

// подключение нужных плагинов для работы
var gulp = require('gulp'); // сам сборщик
var sass = require('gulp-sass'); 
var prefix = require('gulp-autoprefixer');
var cleancss = require('gulp-clean-css');
var watch = require('gulp-watch');
var connect = require('gulp-connect');
var concat = require('gulp-concat');
var rename = require('gulp-rename');
var jsmin = require('gulp-jsmin');
var changed = require('gulp-changed');
var fileinclude = require('gulp-file-include');

// путь к файлам, которые будут собираться/компилироваться
var assets = './assets/';
// путь куда все скидывать
var build = './build/';

// задача для компиляции sass, сжатия, склейки стилей, добавления префиксов
gulp.task('scss', function(){
	gulp.src([
			assets+'sass/base/reset.css',
			assets+'sass/base/jquery-ui.min.css',
			assets+'sass/base/jquery.arcticmodal-0.3.css',
			assets+'sass/base/gridlex-vars.scss',
			assets+'sass/base/gridlex.scss',
			assets+'sass/demomenu.scss',
			assets+'sass/styles.scss',
		])
		.pipe(sass())
		.pipe(prefix())
		.pipe(cleancss())
		.pipe(concat('styles.css'))
		.pipe(rename({ suffix: '.min' }))
		.pipe(changed(build+'css'))
		.pipe(gulp.dest(build+'css'))
});

gulp.task('scripts', function(){
	gulp.src([
			assets+'js/jquery.min.js',
			assets+'js/jquery-ui.min.js',
			assets+'js/jquery.scrollUp.js',
			assets+'js/scrollreveal.min.js',
			assets+'js/jquery.parallax.js',
			assets+'js/isotope.pkgd.min.js',
			assets+'js/jquery.arcticmodal-0.3.min.js',
			assets+'js/custom.js'
		])
		.pipe(jsmin())
		.pipe(concat('custom.js'))
		.pipe(rename({ suffix: '.min' }))
		.pipe(changed(build+'js'))
		.pipe(gulp.dest(build+'js'))
});

gulp.task('server', function() {
	connect.server({
		root: build,
		port: 8888,
	});
});

gulp.task('html', function() {
	gulp.src(assets+'pages/*.html')
		.pipe(fileinclude({
			prefix: '@@',
			basepath: '@file'
		}))
		.pipe(gulp.dest(build));
});

gulp.task('default', ['server', 'scss', 'scripts', 'html'], function(){
	watch('./assets/sass/**/*.scss', function(){ gulp.start('scss') });
	watch('./assets/js/*.js', function(){ gulp.start('scripts') });
	watch('./assets/**/*.html', function(){ gulp.start('html') });	
});
```

# Иконки
Вместо иконочных шрифтов в проект подключается svg файл со всеми иконками.