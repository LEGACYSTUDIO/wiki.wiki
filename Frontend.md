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

# Иконки
Вместо иконочных шрифтов в проект подключается svg файл со всеми иконками.