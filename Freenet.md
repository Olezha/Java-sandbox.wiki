### First notes
- bin/remove_cronjob.sh - убрать автозапуск
- ./run.sh - запуск, остановка, запуск с удержанием консоли

### FMS from sources
```
sudo apt-get install cmake
sudo apt-get install libpoco-dev
cmake -D I_HAVE_READ_THE_README=ON .
make
./fms
```

### Dev
- [Email news](https://www.mail-archive.com/devl@freenetproject.org/)
- Запуск в debug mode:
  - fred - указать в ide work dir ту где установлен Freenet и пуститься с freenet/node/NodeStarter.java#main(String[])
  - plugin - собрать плагин в jar, скопировать в папку src плагина папку fred/src и пуститься с NodeStarter. После этого установить плагин из собранного jar и тогда станут доступны брейкпоинты в плагине
