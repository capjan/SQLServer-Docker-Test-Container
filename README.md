# SQL-Server Test Server (via Docker)

This repository contains a test environment for SQL-Server via Docker.

## Requirements

* Up and running Docker Host and installed docker-compose orchestration.
* Do NOT use this container in production environments without further configuration.

## Info

* SQL-Server 2019

* Connection String

  ```
  Server=localhost;Database=master;User=sa;Password=Your_password123;
  ```

* Stores the database data in a local folder: **sqlserver-data**

* Check compose.yml for further information.

* [SQL-Server image documentation on Docker Hub](https://hub.docker.com/_/microsoft-mssql-serverl)

## macOS Setup

Um SQL Server auf M-Prozessoren auf macOS zu verwenden sind ein paar extra Schritte notwendig, weil
Microsoft mit dem SQL Server offiziell ausschließlich amd64 unterstützt.

Meine Podman versuche sind leider gescheitert und der Container ist immer abgestürzt.

Ich setzt nun auf das leichtgewichtige colima

Installation von Colima mit docker und compose

```zsh
brew install colima docker docker-compose
````

Colima Profil für MSSQL mit vz+Rosetta erstellen

```zsh
colima stop mssql 2>/dev/null || true

colima start mssql \
  --vm-type vz \
  --vz-rosetta \
  --cpu 4 \
  --memory 6 \
  --disk 60
```

mssql profil setzen

```zsh
docker context ls
docker context use colima-mssql
```
