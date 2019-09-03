### TODO
- Видео установки Freenet и FMS. win/linux
- Дока - wiki статьи
  - манифест, data blocks 
  - устройство Freemail, FMS (обновляемый контент)
  - обзор структуры fred

### Install Freenet
```
wget 'https://github.com/freenet/fred/releases/download/build01484/new_installer_offline_1484.jar' -O freenet_installer.jar
java -jar freenet_installer.jar -console
Q: Select target path. Type: Freenet
```
`sudo apt install lynx`

### First notes
- `./bin/remove_cronjob.sh` убрать автозапуск
- `./run.sh` запуск, остановка, запуск с удержанием консоли

### Open Freenet for local net
`vi freenet.ini`
```
fproxy.allowedHosts=*
fproxy.bindTo=0.0.0.0
fproxy.allowedHostsFullAccess=*
```

### FMS from sources
```
sudo apt-get install cmake
sudo apt-get install libpoco-dev
sudo apt-get install build-essential
cmake -D I_HAVE_READ_THE_README=ON .
make
./fms
```

### Open FMS for local net
Options > switch to Advanced mode > HTTP Server > HTTPAccessControl and HTTPAllowedHostHeader fields

> Когда вносишь изменения в настройки есть вероятность потерять доступ к программке. Тут может быть полезным знание как поменять настройки без запуска fms. Так, настройки хранятся в БД. БД - SQLite, это файл fms.db3, нужен sqlite browser с помощью которого можно открыть базу данных, найти и поменять настройки (табличка tblOption).

### FMS notes
> FMS can run be set to use an alternate message base allowing for an entire forum system that no one has to know even exists.

### Dev
- [Email news](https://www.mail-archive.com/devl@freenetproject.org/)
- Запуск в debug mode:
  - fred - указать в ide work dir ту где установлен Freenet и пуститься с freenet/node/NodeStarter.java#main(String[])
  - plugin - собрать плагин в jar, скопировать в папку src плагина папку fred/src и пуститься с NodeStarter. После этого установить плагин из собранного jar и тогда станут доступны брейкпоинты в плагине

### Papers
2017 [Statistical Detection of Downloaders in Freenet](http://ceur-ws.org/Vol-1873/IWPE17_paper_12.pdf)

2013 [Black Ice: The Law Enforcement Freenet](https://retro64xyz.gitlab.io/assets/pdf/blackice_project.pdf)

### Notes
https://github.com/bdimych/freenet-re-downloader