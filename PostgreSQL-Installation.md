 Here are some useful links for installation:

- ``Windows`` - [Install postgres on windows](http://www.postgresqltutorial.com/install-postgresql/)
- ``Ubuntu`` - [Install postgres on ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)
- ``Mac OS`` - [Install postgres on macos](https://launchschool.com/blog/how-to-install-postgresql-on-a-mac)


After installing postgreSQL you need to create two extensions, run the following command in `psql`:
```
\c <your database name>
create extension btree_gin;
create extension pg_trgm;
```