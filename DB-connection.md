## Database  `mysql` 
---
- 1- create a database called `just4giving`

- 2- create a `.env` file, notice that it's a hidden file


- 3- add the following info to your `.env` file 
```
DB_NAME=just4giving
DB_USER=root
DB_PASSWORD=your_mysql_password
JWT_SECRET=your_secret

```

- 4- in the root folder of `just4giving` project run `node api/scripts/sync.js`.

if your connection is established correctly you should see all the tables have been created!!

-seed script (create categories and dummy data): run `node api/scripts/seed.js`.

`note` : `you will do this step only once to create your table if you do it again , your data will be gone and you will create the tables again!!!`

`note` : please use the stable node version `14.xx.x` the version currently is `14.17.0`



- 5- `nodemon index.js`  in the root folder 


Enjoy coding!!

`Samir`