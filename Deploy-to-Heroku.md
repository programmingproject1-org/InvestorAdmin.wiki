# Deploy to Heroku

The Git repository comes with a `Procfile` already configured. In order to deploy the website to Heroku, you need a Heroku account ([Create Heroku account](https://signup.heroku.com/dc) and Heroku CLI ([Install instructions](https://devcenter.heroku.com/articles/heroku-cli)).

**Instructions copied from Heroku's [Getting Started With Laravel tutorial](https://devcenter.heroku.com/articles/getting-started-with-laravel)**
## Creating a new application on Heroku

To create a new Heroku application that you can push to, use the heroku create command:

    $ heroku create
    Creating mighty-hamlet-1982... done, stack is cedar-14
    http://mighty-hamlet-1982.herokuapp.com/ | git@heroku.com:mighty-hamlet-1982.git
    Git remote heroku added

As you can see, a random name was automatically chosen for your application (in the example above, it’s mighty-hamlet-1982).
You are now almost ready to deploy the application. Follow the next section to ensure your Laravel app runs with the correct configuration.

## Setting a Laravel encryption key

The application’s encryption key is used by Laravel to encrypt user sessions and other information. Its value will be read from the `APP_KEY` environment variable.
As it must comply with the rules of the selected cipher in the configuration, the easiest way to generate a valid key is using the `php artisan key:generate --show` command, which will print a key that you can copy and then paste into the next step.

You can simply set environment variables using the heroku config command, so run a `heroku config:set` as the last step before deploying your app for the first time:

    $ heroku config:set APP_KEY=YOUR_KEY_HERE
    Setting config vars and restarting mighty-hamlet-1982... done, v3
    APP_KEY: ZEqur46KTEG91iWPhKGY42wtwi3rtkx2

## Pushing to Heroku

Next, it’s time to deploy to Heroku:

    $ git push heroku master

## Enable Secure cookies

Run:

    $ heroku config:set SESSION_SECURE_COOKIE=true

Note that the Heroku official instructions also recommend trusting Heroku's load balancer to prevent SSL issues but it is not required to follow that step as trusting the load balancer is handled by the `TrustProxies.php` Middleware in the project.