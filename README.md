
# Oracle Database Express Edition

Oracle Database Express Edition that runs within `Docker`.

## Assumption

* You are running within the `docker` network `nginx-proxy`.

## Configuration

Make a copy of `.env.example`, and name it `.env`. Update the configuration accordingly.

## Setup

Build the Oracle container, and start an instance.

      docker-compose up -d

## Usage

From within the `nginx-proxy` network, other containers can access Oracle by its container name `oracle-xe.local`.

## Users

Refer to `.env` for the default user, password and root password.

## Connect to Database

Use [SQL Developer](https://www.oracle.com/database/sqldeveloper/technologies/download/) to connect to the database.

Suggested setup is shown below.

```
Host: localhost (or your server IP)
Port: 1521
Service Name: XEPDB1 (default for Oracle XE)
Database: XE
Username: as set in ORACLE_USR
Password: as set in ORACLE_PWD
```
