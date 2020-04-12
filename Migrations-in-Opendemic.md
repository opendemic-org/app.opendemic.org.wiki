## Introduction

In order to handle db schema changes over time we will use alembic. Every time the db schema will need to change a new migration has to be created. One migration can contain multiple sql queries. 
Migrations need to be idempotent (https://en.wikipedia.org/wiki/Idempotence), which simply means that they can be applied several times, without having side effects. As an example the expression `CREATE TABLE A` is not idempotent, since it will work the first time, but if run twice, it will result in an error of the type: "table A already exists". To make it idempotent we simply change the statement to `IF NOT EXISTS CREATE TABLE A`. This statement can be run as many times as we want, and the end result will always be the same.

## How to create a migration

create the new migration file with an appropriate name

`alembic revision -m "new migration"`

add the sql code into the upgrade section (we do not support downgrading).

## How to run a migration

Set the env variables based on where you want to run the migration. As an example: 

`export FLASK_APP=opendemic`
`export FLASK_ENV=development`
`export LOCAL=1`

and then run:

`alembic upgrade head`

## How to list ordered migrations 

`alembic history`


