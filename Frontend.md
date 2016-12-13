# CSS
Соглашение по именованию CSS-селекторов основывается на методологии [БЭМ](https://ru.bem.info/), на этом заимствования заканчиваются.

Элементы отделяются от блоков двумя подчеркиваниями __

Модификаторы отделяются от элементов двумя дефисами --
```html
<div class="block__element--modifier>...</div>
```

Все js-скрипты подключаются перед закрывающим тегом `</body>`, тем самым это позволит странице загрузиться даже при наличии ошибок в скриптах. 

Желательно использовать Flexbox из-за ее гибкости.

# Сетка
В качестве сетки используется библиотека [Gridlex](http://gridlex.devlint.fr/), основанная на Flexbox.

Сетка Twitter Bootstrap не приветствуется из-за нагроможденной и избыточной структуры.

# Препроцессор CSS
[SASS](http://sass-lang.com/)

# Сборщик
[Gulp](http://gulpjs.com/)

Плагины:
* gulp-sass
* gulp-autoprefixer
* gulp-minify

Пример Gulpfile.js
```javascript
'use strict';

var gulp = require('gulp');
var sass = require('gulp-sass');
var prefix = require('gulp-autoprefixer');

var sass_path = './sass/**/*.scss';
var css_path = './css';

gulp.task('sass', function(){
	gulp.src(sass_path)
		.pipe(sass().on('error', sass.logError))
		.pipe(prefix())
		.pipe(gulp.dest(css_path))
		.pipe(reload());
});

gulp.task('default', ['sass'], function(){
	reload.listen();
	gulp.watch(sass_path, ['sass']);
});
```

# Иконки
Вместо иконочных шрифтов в проект подключается svg файл, хранящий в себе все иконки.