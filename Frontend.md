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
* [gulp-watch](https://www.npmjs.com/package/gulp-connect) - слежение за изменениями файлов
* [gulp-clean](https://www.npmjs.com/package/gulp-clean) - удаляет файлы и директории
* [gulp-file-include](https://www.npmjs.com/package/gulp-file-include) - шаблонизатор
* [gulp.spritesmith](https://www.npmjs.com/package/gulp.spritesmith) - генератор спрайтов


Пример Gulpfile.js
```javascript
'use strict';

var gulp = require('gulp');
var sass = require('gulp-sass');

var sass_path = './sass/**/*.scss';
var css_path = './css';

gulp.task('sass', function(){
	gulp.src(sass_path)
		.pipe(sass().on('error', sass.logError))
		.pipe(gulp.dest(css_path))
});

gulp.task('default', ['sass'], function(){
	gulp.watch(sass_path, ['sass']);
});
```

# Иконки
Вместо иконочных шрифтов в проект подключается svg файл, хранящий в себе все иконки.