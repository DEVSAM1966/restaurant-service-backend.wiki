# Project: Restaurant Service Backend.

## Introduction

This project implements an application or RESTful API for a restaurant.  Its purpose is to manage the menus requested by the restaurant's customers.


## The requirements of application

The requirements to be met are:

1. The application assigns a number to each table.
2. We can add or delete dishes from a table.
3. It saves dish orders for each customer who sits at table number X.
3. We can create, read, update and delete menus and prices in the application.
4. The application saves the customer's payment method.
5. The application gets a list of what was charged to customers for a range of days, weeks or months.
6. It should also be able to add  ingredients and prices (all the ingredients needed to make the dishes offered on the restaurant's menu).
7. The application must be able to print the ticket and lists. 
8. Equip the application with access security using JWT tokens.
9. It is also necessary to implement user interfaces to be able to interact with the application (Frontend).

The frontend (this is the part that users see) will be built with:
- Angular version 25.X.X or higher.
- JWT tokens for application access.

## Backend

This part is the business logic and it will be a hosted privately together with the database. The backend will be built with:

- Hexagonal architecture.
- Java version 25.
- Spring Boot version 4.x.x (requires Java 17 as a minimum; we will use Java 25).

The application uses the following llibraries:

- MapStruct 1.6.3
- Lombok 1.18.40 or higher.
- lombok-mapstruct-binding 0.2.0
- Maven Compiler Plugin 3.12.1

Java 25 is necessary in this specific stack because using Java 21 with Spring Boot 4, MapStruct 1.6.3 causes runtime failures. The Lombok version is also important and must be compatible with Java 25.


## Database

We will use a relation database.  We can to choose between MySQL, PostgreSQL or Oracle Database.

The database will be saved into Docker's contair both in the development stage and in production and it allows us one minimum installation.

We're attaching a Chen diagram of the database:
