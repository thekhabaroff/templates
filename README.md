<div align="center">

# Web Templates

### Коллекция статических шаблонов сайтов и страниц-заглушек

[![GitHub repo size](https://img.shields.io/github/repo-size/thekhabaroff/templates)](https://github.com/thekhabaroff/templates)
[![GitHub stars](https://img.shields.io/github/stars/thekhabaroff/templates)](https://github.com/thekhabaroff/templates/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/thekhabaroff/templates)](https://github.com/thekhabaroff/templates/forks)
[![GitHub last commit](https://img.shields.io/github/last-commit/thekhabaroff/templates)](https://github.com/thekhabaroff/templates/commits/master)

</div>

---

## О проекте

В репозитории собраны самостоятельные статические шаблоны для демонстрационных сайтов и страниц-заглушек. Каждый вариант находится в отдельном каталоге с `index.html` и нужными ему стилями, скриптами и изображениями.

Шаблоны можно просматривать локально, использовать для прототипов или раздавать через веб-сервер. Коллекцию также можно подключить как источник страниц для RemnaNode: файлы выбранного шаблона копируются в `/var/www/html`.

## Особенности

- 11 вариантов страниц в отдельных каталогах;
- CSS, JavaScript, изображения и иконки хранятся вместе с соответствующим шаблоном;
- для установки на сервер достаточно скопировать каталог шаблона целиком;
- это статические страницы: серверная часть и реальные аккаунты, загрузки или другие сервисные функции не входят в репозиторий.

## Шаблоны

| Каталог | Описание |
| --- | --- |
| [`503 error pages/v1`](https://github.com/thekhabaroff/templates/tree/master/503%20error%20pages/v1) | Страница ошибки 503 на русском языке |
| [`503 error pages/v2`](https://github.com/thekhabaroff/templates/tree/master/503%20error%20pages/v2) | Альтернативный вариант страницы ошибки 503 |
| [`10gag`](https://github.com/thekhabaroff/templates/tree/master/10gag) | Макет сайта с мемами |
| [`YouTube endless captcha`](https://github.com/thekhabaroff/templates/tree/master/YouTube%20endless%20captcha) | Макет видеосервиса |
| [`convertit`](https://github.com/thekhabaroff/templates/tree/master/convertit) | Макет видеоредактора и конвертера |
| [`converter`](https://github.com/thekhabaroff/templates/tree/master/converter) | Макет конвертера файлов |
| [`downloader`](https://github.com/thekhabaroff/templates/tree/master/downloader) | Макет менеджера загрузок |
| [`filecloud`](https://github.com/thekhabaroff/templates/tree/master/filecloud) | Макет облачного хранилища файлов |
| [`games-site`](https://github.com/thekhabaroff/templates/tree/master/games-site) | Макет сайта с ретро-играми |
| [`modmanager`](https://github.com/thekhabaroff/templates/tree/master/modmanager) | Макет менеджера игровых модификаций |
| [`speedtest`](https://github.com/thekhabaroff/templates/tree/master/speedtest) | Макет проверки скорости сети |

## Превью

<details>
<summary>Менеджер игровых модификаций</summary>

![Менеджер игровых модификаций](https://github.com/user-attachments/assets/e9f4253d-f55e-4ca1-a174-b9184a42f5d9)
</details>

<details>
<summary>Ретро-игровой портал</summary>

![Ретро-игровой портал](https://github.com/user-attachments/assets/0b6672e7-73da-416b-b2ab-58d82a4af0bd)
</details>

<details>
<summary>Сайт с мемами</summary>

![Сайт с мемами](https://github.com/user-attachments/assets/e50f1b4c-1927-47c7-ae70-a78981aa4a56)
</details>

<details>
<summary>Видеоредактор и конвертер</summary>

![Видеоредактор и конвертер](https://github.com/user-attachments/assets/6791d52c-806a-4acc-8ffc-9d6ab762163f)
</details>

<details>
<summary>Конвертер файлов</summary>

![Конвертер файлов](https://github.com/user-attachments/assets/874cd460-02a6-42bb-9a88-a38d975fe755)
</details>

<details>
<summary>Менеджер загрузок</summary>

![Менеджер загрузок](https://github.com/user-attachments/assets/a6126b23-05ad-482c-8c02-5a7f87679a41)
</details>

<details>
<summary>Проверка скорости сети</summary>

![Проверка скорости сети](https://github.com/user-attachments/assets/5e3a4136-40d1-41d5-b003-d90d6774889f)
</details>

<details>
<summary>Облачное хранилище</summary>

![Облачное хранилище](https://github.com/user-attachments/assets/011fb444-6e0b-4e1e-9bc6-1a519ba1e7cb)
</details>

<details>
<summary>Видеосервис</summary>

![Видеосервис](https://github.com/user-attachments/assets/22210ec3-8a2a-4845-b88d-cb07f07975ed)
</details>

<details>
<summary>Страница ошибки 503</summary>

![Страница ошибки 503](https://github.com/user-attachments/assets/654b1cab-f2bf-452d-9fd9-9cdc1a28a2fd)
</details>

## Скачать и установить шаблон

Склонируйте репозиторий из ветки `master`:

```bash
git clone --depth 1 --branch master https://github.com/thekhabaroff/templates.git templates
```

Скопируйте всё содержимое нужного каталога в корень сайта. Например, чтобы установить первую версию страницы 503:

```bash
sudo mkdir -p /var/www/html
sudo cp -a "templates/503 error pages/v1/." /var/www/html/
```

Для другого шаблона замените путь `templates/503 error pages/v1/` на нужный каталог из таблицы. Копируйте каталог целиком, чтобы вместе с `index.html` попали связанные с ним ресурсы.

Если сайт обслуживается NGINX, директива `root` должна указывать на каталог с файлами шаблона. Проверьте, что в этом каталоге находится `index.html`.

## Технологии

- **HTML5** — структура страниц;
- **CSS3** — оформление и анимация;
- **JavaScript** — клиентская интерактивность.

## Структура репозитория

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

В каталогах шаблонов находятся `index.html` и необходимые для страницы ресурсы.

## Благодарность

Коллекция основана на шаблонах из репозитория [forestsnet/sni-templates](https://github.com/forestsnet/sni-templates). Спасибо авторам исходной коллекции.

## Вклад в проект

Предложения и сообщения об ошибках можно отправлять через [Issues](https://github.com/thekhabaroff/templates/issues). Изменения можно предложить через Pull Request.

## Лицензия

В корне репозитория пока нет файла `LICENSE`, поэтому условия повторного использования шаблонов не определены.
