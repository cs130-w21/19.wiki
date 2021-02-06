Here are the steps to run the backend locally.
1. First, `npm install` all the required backend dependencies

```sh
npm install 
```
2. Then, install postgresql 12.4 on your local machine. For mac, you can use [this](https://postgresapp.com/).

3. Then, run the backend locally by doing:
```
PG_CONNSTR='postgresql://DBUSER_HERE:PASSWORD_HERE@localhost:5432/DATABASE_NAME_HERE' npm run dev-server
```

Normally, `DBUSER_HERE` is `postgres`, and there's no password. There should be a default database named `postgres`, so you can just copy and paste the following:
```
PG_CONNSTR='postgresql://postgres:@localhost:5432/postgres' npm run dev-server
```