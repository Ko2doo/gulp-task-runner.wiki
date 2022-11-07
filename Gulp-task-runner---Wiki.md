## Особенности сборки
* используется препроцессор [SCSS](https://sass-lang.com/)
* используется транспайлер [Babel](https://babeljs.io/) для поддержки современного JavaScript (ES6) в браузерах
* используется [Webpack](https://webpack.js.org/) для сборки JavaScript-модулей
* используется [browsersync](https://browsersync.io/) для запуска локального сервера и отслеживания прогресса разработки в реальном времени
* используется [Gulp](https://gulpjs.com/) для автоматизации рабочего процесса и сборки проекта
* используются миксины для создания сетки [Bootstrap](https://bootstrap5.ru/docs/layout/grid#sass)
* используется RFS - Response font sizes [RFS](https://github.com/twbs/rfs/tree/v9.0.3)
* используется [Normalize.css](https://necolas.github.io/normalize.css/)
* используется .editerconfig для поддержки согласования стиля кодирования между несколькими разработчиками [editorconfig](https://editorconfig.org/) список плагинов необходимых для работы конфига в вашей IDE/редакторе кода, можно найти на [Странице загрузки плагинов](https://editorconfig.org/#download)
* используется конфигурация для совместного использования целевых браузеров и версий Node.js между различными интерфейсными инструментами .browserslistrc [больше информации](https://github.com/browserslist/browserslist#readme)
* используется stylelint мощный современный линтер, который поможет вам избежать ошибок и обеспечить соблюдение соглашений в ваших стилях. [Страница проекта](https://stylelint.io/)
* используется [Eslint](https://eslint.org/)

***

## Установка
* установите node.js
   * 1 способ: Обычная установка [NodeJS](https://nodejs.org/en/)
   * 2 способ: Рекомендую установить NVM для управления версиями node.js [подробнее](https://github.com/nvm-sh/nvm#intro)
* установите глобально:
    * [Gulp](https://gulpjs.com/): ```npm i -g gulp``` или ```npm i -g gulp-cli```
* скачайте сборку с помощью [Git](https://git-scm.com/downloads): ```git clone https://github.com/Ko2doo/gulp-task-runner.git```
* перейдите в скачанную папку со сборкой: ```cd gulp-task-runner```
* скачайте необходимые зависимости: ```npm i```
* чтобы начать работу, введите команду: ```npm run dev``` или просто ```gulp``` (режим разработки)
* чтобы собрать проект, введите команду ```npm run build``` (режим сборки)

Если вы всё сделали правильно, у вас должен открыться браузер с локальным сервером. Режим сборки предполагает оптимизацию проекта: сжатие изображений, минифицирование CSS и JS-файлов для загрузки на сервер.
