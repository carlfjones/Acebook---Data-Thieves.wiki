# Travis & Heroku deployment:

Heroku has an API key that we need to encrypt to link to Travis. The key can be regenerated in case of hacking 
* travis encrypt $(heroku auth:token) # it encrypts the Heroku key and prints it in the command line
* travis encrypt $(heroku auth:token) --add deploy.api_key # upadtes .yml file with the encrypted key.

Connect to Heroku
* Create account 
* Login from the command line -$ heroku login, -$ git remote set-url https://git.heroku.com/[project name]



