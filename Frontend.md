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

[Репозиторий для клонирования](https://github.com/nazar9505/empty_frontend_project_structure)

``` ruby
project/
+--assets/                    # файлы проекта до сборки
   +--img/                    # изображения до сжатия
   +--fonts/                  # шрифты
   +--sass/                   # sass
   ¦  +--base/           
   ¦  ¦  +--components/       # блоки sass, библиотеки
   ¦  ¦  +--mixins/           # миксины sass
   ¦  +--variables.scss       # переменные sass
   ¦  +--main.scss            # @include components, vendor
   +--js/                     # js
   ¦  +--base/
   ¦  ¦  +--vendor/           # e.g. JQuery
   ¦  ¦  +--components/       # прочие плагины
   ¦  +--main.js
   +--svg/
   +--pages/                  # html
      +--/blocks              # повторяющиеся блоки (header, footer, ...)
      +--index.html           # html
      +--...                 
+--build/                     # файлы проекта после сборки
   +--css/               
   ¦  +--styles.min.css       # минимизированный css
   +--js/
   ¦  +--custom.min.js        # минимизированный js
   +--img/
   ¦  +--svg/                 # цельный файл svg
   +--fonts/                  # шрифты
   +--index.html              # index.html
   +--...                     # тут же остальные html файлы после сборки
+--gulpfile.js           
+--package.json
+--.gitignore                 # ignore node_modules | ignore build
```

# Сборщик
[Gulp](http://gulpjs.com/)

Для работы сборщика требуется [node.js](https://nodejs.org/en/) и пакетный менеджер npm.

Установка плагинов:

```bash
npm install ПЛАГИНЫ --save-dev
```

Установка плагинов из package.json

```bash
npm install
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
* [gulp-debug](https://www.npmjs.com/package/gulp-debug) - информация по файлам, которые отслеживает gulp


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

# Иконки
Вместо иконочных шрифтов в проект подключается svg файл со всеми иконками.