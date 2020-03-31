## Introduction

In order to handle db schema changes over time we will use flask-migrate, which is based on alembic. Every time the db schema will need to change a new migration has to be created. One migration can contain multiple sql queries. 
Migrations need to be idempotent (https://en.wikipedia.org/wiki/Idempotence), which simply means that they can be applied several times, without having side effects. As an example the expression `CREATE TABLE A` is not idempotent, since it will work the first time, but if run twice, it will result in an error of the type: "table A already exists". To make it idempotent we simply change the statement to `IF NOT EXISTS CREATE TABLE A`. This statement can be run as many times as we want, and the end result will always be the same.

## Versions

We will adopt a versioning system of two digits. The first one will represent a major release, the second one a minor release. So if we're currently in version 1.0, the next migration, if part of a minor release will have the number 1.1, if part of a major release 2.0. 

## How to create a migration

Just create a new file in the migration folder, follow the template of the other migrations and apply the correct version number and give a suitable name representing the logical function of the migration. Then run 

`flask db upgrade`