## Description
##### Welcome to my Mobile Banking POC!
This is an application that can scale to contain multiple modules for different use cases (login, deposit, withdrawal, etc.) The app provides a central navigation system and lazy loads the other modules as needed. 

The Mobile Banking App is an application constructed using:
* Spring Boot (Back End)
* Cassandra (Database) 
* Angular (Front End)

The Front End (Angular) of the app is only responsible for the client side part of application and does not contain any logic to process the application's data, therefore it must communicate with the Back End (Spring Boot and Cassandra) to consume the Rest API endpoints, which are in a different location.

#### Objectives
* Centralized login for all customers.
* Be able to scale to meet future needs.

## Current State
At the moment, this application contains the basic functionality of a Mobile Banking application (sign up, login, deposit, withdrawal, and account deletion.)


