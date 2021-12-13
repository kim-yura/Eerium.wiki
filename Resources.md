## Npm install
- npm init -y
- npm install express@^4.0.0 (add .gitignore file)
- npm install nodemon --save-dev
    - updates: "start": "nodemon index.js"
    - fina version
    ```js
    "scripts": {
      "start": "per-env",
      "start:development": "nodemon -r dotenv/config ./bin/www",
      "start:production": "node ./bin/www"
    }
  ```
- npm install pug@^2.0.0
- npm install csurf@^1.0.0
- npm install cookie-parser@^1.0.0
- npm install dotenv --save-dev
- npm install per-env
  - then update your npm scripts to final
- npm install morgan
- npm install per-env
- npm install dotenv dotenv-cli --save-dev
- npm install sequelize@^5.0.0 pg@^8.0.0
- npm install sequelize-cli@^5.0.0 --save-dev
  - add .sequelizerc file to the root
  - create database reading_list;
  - create user reading_list_app with encrypted password '«a strong password for the reading_list_app user»';
  - grant all privileges on database reading_list to reading_list_app;
- npm install express-validator@^6.0.0
- npm install bcryptjs
- npm install express-session
- npm install connect-pg-simple
- npm install cors