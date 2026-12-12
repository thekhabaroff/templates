Чтобы загрузить шаблон себе, перейдите в папку, указанную в конфиге nginx вашего сайта и выполните следующие команды

<pre lang="markdown">
mkdir -p assets
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/apple-touch-icon.png
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/favicon-96x96.png
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/favicon.ico
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/favicon.svg
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/index.html
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/site.webmanifest
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/web-app-manifest-192x192.png
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/web-app-manifest-512x512.png
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/assets/script.js   -P assets
wget https://raw.githubusercontent.com/thekhabaroff/templates/master/converter/assets/style.css    -P assets
</pre>

Нужные файлы будут загружены, а папка assets создастся автоматически.
