# Install
* Lunch docker containers `$ docker-compose up -d`
* Install composer `$ composer install`
* Create database `$ php bin/console doctrine:database:create`
* Update doctrine schema `$ php bin/console doctrine:schema:update --force`

# Webpack et Yarn et Npm
* `$ npm install`
* compile assets once `$ yarn encore dev`
* or, recompile assets automatically when files change `$ yarn encore dev --watch`
* on deploy, create a production build `$ yarn encore production`

# Use project
* Create user : `$ php bin/console user:create`
* Promote user : `$ php bin/console user:promote`

