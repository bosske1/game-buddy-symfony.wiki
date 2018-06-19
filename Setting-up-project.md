
1. clone repository
`git clone https://github.com/bosske1/game-buddy-symfony.git symfony-gb`

2. install defined dependencies from composer.json with:
`composer install`

3. configure database user, pass, db name under following line in .env
` # Configure your db driver and server_version in config/packages/doctrine.yaml`
4. run command to create database (if you didn't create manually)
> php bin/console doctrine:database:create
5. update your database based on entities
> php bin/console doctrine:schema:create