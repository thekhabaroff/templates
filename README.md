# Web Templates

Коллекция самостоятельных статических веб-шаблонов для демонстрационных сайтов и страниц-заглушек. Репозиторий: [thekhabaroff/templates](https://github.com/thekhabaroff/templates), основная ветка — `master`.

Каждый вариант хранится в отдельном каталоге: `index.html` и связанные с ним CSS, JavaScript, изображения и другие ресурсы находятся вместе. Коллекцию можно использовать вручную или подключить как источник шаблонов для установщика RemnaNode.

## Шаблоны

| Каталог | Описание |
| --- | --- |
| [`503 error pages/v1`](https://github.com/thekhabaroff/templates/tree/master/503%20error%20pages/v1) | Страница ошибки 503 на русском языке |
| [`503 error pages/v2`](https://github.com/thekhabaroff/templates/tree/master/503%20error%20pages/v2) | Альтернативный вариант страницы ошибки 503 |
| [`10gag`](https://github.com/thekhabaroff/templates/tree/master/10gag) | Макет сайта с мемами |
| [`YouTube endless captcha`](https://github.com/thekhabaroff/templates/tree/master/YouTube%20endless%20captcha) | Макет видеосервиса |
| [`convertit`](https://github.com/thekhabaroff/templates/tree/master/convertit) | Макет редактора и конвертера видео |
| [`converter`](https://github.com/thekhabaroff/templates/tree/master/converter) | Макет конвертера файлов |
| [`downloader`](https://github.com/thekhabaroff/templates/tree/master/downloader) | Макет менеджера загрузок |
| [`filecloud`](https://github.com/thekhabaroff/templates/tree/master/filecloud) | Макет облачного хранилища файлов |
| [`games-site`](https://github.com/thekhabaroff/templates/tree/master/games-site) | Макет сайта с ретро-играми |
| [`modmanager`](https://github.com/thekhabaroff/templates/tree/master/modmanager) | Макет менеджера игровых модификаций |
| [`speedtest`](https://github.com/thekhabaroff/templates/tree/master/speedtest) | Макет проверки скорости сети |

## Скачать и установить шаблон

Склонируйте репозиторий на сервер:

```bash
git clone --depth 1 --branch master https://github.com/thekhabaroff/templates.git
```

Скопируйте **всё содержимое** нужного каталога в корень сайта. Например, чтобы установить вариант страницы 503:

```bash
sudo mkdir -p /var/www/html
sudo cp -a "templates/503 error pages/v1/." /var/www/html/
```

Для другого шаблона замените путь `templates/503 error pages/v1/` на нужный каталог из таблицы. Копируйте каталог целиком, чтобы вместе с HTML-файлом попали все ресурсы шаблона.

Если сайт обслуживается NGINX, его `root` должен указывать на каталог, куда скопированы файлы. Убедитесь, что в этом каталоге находится `index.html`.

## Структура

```text
templates/
├── 503 error pages/
│   ├── v1/
│   └── v2/
├── 10gag/
├── YouTube endless captcha/
├── convertit/
├── converter/
├── downloader/
├── filecloud/
├── games-site/
├── modmanager/
├── speedtest/
└── README.md
```

В корневом `README.md` перечислены варианты, для которых в репозитории есть `index.html`. Вложенные каталоги содержат необходимые для каждого варианта файлы и ресурсы.

## Ограничения

Это статические шаблоны. Если интерфейс показывает обработку, загрузку, вход или другие действия, для их полноценной работы может потребоваться серверная часть, которой в этой коллекции нет.

## Лицензия

В корне репозитория пока нет файла `LICENSE`, поэтому условия повторного использования шаблонов не определены.
