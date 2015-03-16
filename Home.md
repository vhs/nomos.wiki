### Onboarding


## Installation
1. Currently MMP requires NGINX, Mysql, and PHP5.6.

The easiest way to get those is to download this:

https://bitnami.com/stack/nginx


2. Clone the repo into the root directory

3. Copy conf/config.ini.php.template into conf/config.ini.php and edit the file with appropriate passwords and variables

4. cd into tools/ and follow the directions of the readme to setup the database

5. You're done! Default account is vhs/password.




## Structure

/vhs is a framework

/app is the server side SOA app, contracts and domain patterns

/Web is the client, it is angularjs
It consumes JSON Web services from /app and it is a pure client side javascript framework

The ngnix.conf might help understand how the mapping to endpoints works in /app

/scripts is all the legacy code, replace with services and client UIs if you come across it

/tests has unit tests that test the /vhs framework and will help understand how the domain objects, schema definitions, services, endpoints and contracts all work

SOA is the core of the design philosophy here