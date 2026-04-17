# 🐬 MySQL Docker - Entorno de Desarrollo

## 🚀 Requisitos

* Docker instalado

## ⚙️ Configuración

1. Clonar repositorio:

```bash
git clone https://github.com/EcoName89/prueba-bd-docker.git

```


2. Levantar contenedor:

```bash
docker compose up -d
```
3. Conectar a BD por CLI
```bash
docker exec -it mysql_dev mysql -u dev -p
```
  *Password: dev123

```bash
USE mi_base;
SHOW TABLES;
```

## 🔌 Conexión

* Host: localhost
* Puerto: 3306
* Usuario: dev
* Password: dev123
* DB: mi_base

## 🛑 Detener servicio

```bash
docker compose down
```

## ⚠️ Reiniciar desde cero (reset BD)

```bash
docker compose down -v
docker compose up -d
```
