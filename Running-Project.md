<h1 align="center"> 🚀 <b>START PROJECT</b> </h1>

<h3> Install All Dependencies </h3>

```
# backend
cd backend
npm install
npm run build

# frontend
cd frontend
npm install
```

To backend you need to add .env file with random symbols <b>APP_KEYS</b> and <b>API_TOKEN_SALT</b>

All info can be found in <i>.env.example</i> file.

<br>

Also to start project with existing data objects and relations, it is important to import configuration file.

```
gums.tar.gz.enc # Файл конфигурации
gums # encription key
```

<h3> Importing project data </h3>

```
cd backend 
npm run strapi import -- -f gums.tar.gz.enc --key gums
```

<hr />
<br>
<h3 align='center'><b>Running project</b></h3>

```
# backend
cd backend
npm run develop

# frontend
cd frontend
npm start
```