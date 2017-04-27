Собирает фронтекнд gulp (быстрый, простой, многопоточный).

[Gulp](http://gulpjs.com/)

На данный момент (1.2017) в проектах используется альфа версия галпа 4.0, пока никаких ошибок и багов не обнаружено.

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
* [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps) - показывает реальную структуру файлов до сборки


Пример Gulpfile.js
```javascript
/**

	TODO:
	- Gulpfile.js

 */

'use strict';


// require all modules 
const gulp 			= require('gulp');
const sass 			= require('gulp-sass');
const autoprefixer 	= require('gulp-autoprefixer');
const sourcemaps 	= require('gulp-sourcemaps');
const rename 		= require('gulp-rename');
const gulpif 		= require('gulp-if');
const jsmin 		= require('gulp-jsmin');
const concat 		= require('gulp-concat');
const imagemin 		= require('gulp-imagemin');
const fileinclude 	= require('gulp-file-include');
const svg 			= require('gulp-svg-sprite');
const connect 		= require('gulp-connect');
const livereload	= require('gulp-livereload');
const del 			= require('del');

// is development
const isDevelopment = !process.env.NODE_ENV || process.env.NODE_ENV == 'development';

// all paths
const path = {
	assets: {
		fonts: 	'assets/fonts/*',
		img: 	'assets/img/**/*',
		js: 	'assets/js/',
		pages: 	'assets/pages/*.html',
		scss: 	'assets/scss/main.scss',
		svg: 	'assets/svg/*.svg',
	},
	build: {
		base:	'build/',
		fonts: 	'build/fonts/',
		img: 	'build/img/',
		js: 	'build/js/',
		css: 	'build/css/',
		svg: 	'build/img/svg',
	},
	watch: {
		js: 	'assets/js/**/*.js',
		pages: 	'assets/pages/**/*.html',
		scss: 	'assets/scss/**/*.scss',
		svg: 	'assets/svg/*.svg',
		img: 	'assets/img/**/*.*',
		fonts: 	'assets/fonts/**/*.*'
	}
};




/*=================================
=            dev tasks            =
=================================*/

// assembly css
gulp.task('dev:scss', function(){
	return gulp.src(path.assets.scss)
		.pipe(gulpif(isDevelopment, sourcemaps.init()))
		.pipe(sass().on('error', sass.logError))
		.pipe(autoprefixer())
		.pipe(concat('styles.css'))
		.pipe(rename({ suffix: '.min' }))
		.pipe(gulpif(isDevelopment, sourcemaps.write()))
		.pipe(gulp.dest(path.build.css))
		.pipe(livereload());
});

// assembly js
gulp.task('dev:js', function(){
	return gulp.src([
			path.assets.js+'vendor/jquery.min.js',
			path.assets.js+'components/owl.carousel.min.js',
			path.assets.js+'components/scrolloverflow.min.js',
			path.assets.js+'components/jquery.fullPage.min.js',
			path.assets.js+'main.js',
		])
		.pipe(gulpif(isDevelopment, sourcemaps.init()))
		.pipe(gulpif(!isDevelopment, jsmin()))
		.pipe(concat('custom.js'))
		.pipe(rename({ suffix: '.min' }))
		.pipe(gulpif(isDevelopment, sourcemaps.write()))
		.pipe(gulp.dest(path.build.js))
		.pipe(livereload());
});

// assembly html
gulp.task('dev:html', function() {
	return gulp.src(path.assets.pages)
		.pipe(fileinclude({
			prefix: '@@',
			basepath: '@file'
		}))
		.pipe(gulp.dest(path.build.base))
		.pipe(livereload());
});

// assembly images
gulp.task('dev:img', function(){
	return gulp.src(path.assets.img)
		.pipe(imagemin({
			progressive: true,
			interlaced: true
		}))
		.pipe(gulp.dest(path.build.img));
});

// assembly fonts
gulp.task('dev:fonts', function(){
	return gulp.src(path.assets.fonts)
		.pipe(gulp.dest(path.build.fonts));
});

// assembly svg 
gulp.task('dev:svg', function(){
	var svgConfig = {
	    shape: {
	        dimension: {
	            maxWidth: 30,
	            maxHeight: 30,
	            attributes: false
	        },
	        spacing: {
	            padding: 0
	        },
	        transform: ['svgo']
	    },
	    svg: {
	        xmlDeclaration      : false,
	        doctypeDeclaration  : false
	    },
	    mode: {
	        css: false,
	        view: false,
	        defs: false,
	        stack: false,
	        symbol: {
	            dest: 'svg',
	            sprite: 'sprite.svg',
	            bust: false,
	            example: true
	        }
	    }
	};
    return gulp.src(path.assets.svg)
        .pipe(svg(svgConfig))
        .pipe(gulp.dest(path.build.img));
});

/*=====  End of dev tasks  ======*/

//  task server
gulp.task('server', function() {
	connect.server({
		host: 'localhost',
		root: path.build.base,
		port: 2000,
	});
});

// task dev
gulp.task('dev', gulp.parallel(
	'dev:scss',
	'dev:svg',
	'dev:js',
	'dev:img',
	'dev:fonts',
	'dev:html'
));

// delete build directory
gulp.task('clean', function (){
	return del(path.build.base);
});

// watch tasks
gulp.task('watch', function(){
	livereload.listen();
	gulp.watch(path.watch.scss, gulp.series('dev:scss'));
	gulp.watch(path.watch.fonts, gulp.series('dev:fonts'));
	gulp.watch(path.watch.pages, gulp.series('dev:html'));
	gulp.watch(path.watch.svg, gulp.series('dev:svg', 'dev:html'));
	gulp.watch(path.watch.js, gulp.series('dev:js'));
	gulp.watch(path.watch.img, gulp.series('dev:img'));
});

// default task
gulp.task('default', gulpif(isDevelopment,
	gulp.series('dev', gulp.parallel('watch', 'server')),
	gulp.series('clean', 'dev'))
);
```