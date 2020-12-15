https://docs.microsoft.com/ru-ru/sql/linux/quickstart-install-connect-docker?view=sql-server-ver15&pivots=cs1-bash

```
sudo docker pull mcr.microsoft.com/mssql/server:2019-latest
sudo docker run -e "ACCEPT_EULA=Y" -e "SA_PASSWORD=Qwertyu8" \
   -p 1433:1433 --name mssql1 -h mssql1 \
   -d mcr.microsoft.com/mssql/server:2019-latest
sudo docker ps -a
```