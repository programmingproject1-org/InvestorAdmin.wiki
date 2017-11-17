# Get the source code

## Install Composer
1. Install Composer ([Install instructions](https://getcomposer.org/doc/00-intro.md))
2. `composer global update` to ensure Composer is up-to-date

## Clone Git repo
1. Switch to the parent directory where you want the source to be downloaded to, eg: `mkdir -p ~/working`
2. Clone the source repo: https://github.com/programmingproject1-org/InvestorAdmin.git
3. Switch into the directory and run `composer install --prefer-source` to install the dependencies
4. Rename `.env.example` to `.env`
5. Run `php artisan key:generate`