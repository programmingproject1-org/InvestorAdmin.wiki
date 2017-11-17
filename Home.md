# Guides

## User Manual

The InvestorAdmin website allows Administrators to perform actions on other users (Investors and Administrators) such as editing their details, resetting their accounts. It also allows to view the operations performed by the users. It also enables administrators to edit brokerage fees.

* Hosted at: https://fierce-thicket-41705.herokuapp.com/

* Authentication
    * [Sign in](https://github.com/programmingproject1-org/InvestorAdmin/wiki/Sign-in)
    * [Sign out](https://github.com/programmingproject1-org/InvestorAdmin/wiki/Sign-out)

* User management
    * [View all users](https://github.com/programmingproject1-org/InvestorAdmin/wiki/View-all-users)
    * [User Actions](https://github.com/programmingproject1-org/InvestorAdmin/wiki/User-actions)
        * [View user details](https://github.com/programmingproject1-org/InvestorAdmin/wiki/View-user-details)
        * [View user's portfolio](https://github.com/programmingproject1-org/InvestorAdmin/wiki/View-user's-portfolio)
        * [View user's history](https://github.com/programmingproject1-org/InvestorAdmin/wiki/View-user's-history)
        * [Edit a user](https://github.com/programmingproject1-org/InvestorAdmin/wiki/Edit-a-user)
        * [Reset a user account](https://github.com/programmingproject1-org/InvestorAdmin/wiki/Reset-a-user-account)
        * [Delete a user](https://github.com/programmingproject1-org/InvestorAdmin/wiki/Delete-a-user)

* Brokerage fee management
    * [Edit brokerage fees](https://github.com/programmingproject1-org/InvestorAdmin/wiki/Edit-brokerage-fees)

## Development Guide

* [Set up the project locally](https://github.com/programmingproject1-org/InvestorAdmin/wiki/Get-the-source-code)
* [Deploy to Heroku]()

Note that the Heroku official instructions recommend trusting Heroku's load balancer to prevent SSL issues but it is not required to follow that step as trusting the load balancer is handled by the `TrustProxies.php` Middleware in the project.