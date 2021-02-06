Here are the steps to run the backend locally.
1. First, `npm install` all the required backend dependencies

```sh
npm install 
```
2. Then, install postgresql 12.4 on your local machine. For mac, you can use [this](https://postgresapp.com/).

3. Then, run the backend locally by doing:
```sh
PG_CONNSTR='postgresql://DBUSER_HERE:PASSWORD_HERE@localhost:5432/DATABASE_NAME_HERE' npm run dev-server
```

In most cases, just run the following
```sh
PG_CONNSTR='postgresql://postgres:@localhost:5432/postgres' npm run dev-server
```

In windows systems, this won't work since it will interpret `PG_CONNSTR` as the actual command. You need to set `PG_CONNSTR` as the environment variable separately in the shell, and run `npm run-dev-server` after it.