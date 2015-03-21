### Onboarding


## Requirements

MMP requires PHP5.6, NGINX, and MySQL.


Many language structures introduced in PHP5.6

## Test Server Installation
1. Go [here](https://github.com/vhs/membership-manager-pro/wiki/Contributing)
2. Follow the instructions
3. You're done! Default account is vhs/password.




## Structure

/vhs is a framework

/app is the server side SOA app, contracts and domain patterns

/Web is the client, it is angularjs
It consumes JSON Web services from /app and it is a pure client side javascript framework

The ngnix.conf might help understand how the mapping to endpoints works in /app

/scripts is all the legacy code, replace with services and client UIs if you come across it

/tests has unit tests that test the /vhs framework and will help understand how the domain objects, schema definitions, services, endpoints and contracts all work

SOA is the core of the design philosophy here