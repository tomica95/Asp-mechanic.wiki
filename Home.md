# Welcome to Automechanic repairs project

## Description

 Automechanic repair project is built to serve mostly for companies that have vehicle maintenance.

 The project is built like API application

 User with role of manager has full controll of all entities(insert,update,delete,select). Manager can add cars, add repair tasks, add mechanics that have to work on cars or to change them, delete them and etc

 The project is built on multilayer architecture, followed by Command Query Responsibility Segregation - CQRS pattern.

## Achitecture
* DataAccess layer is built to hold configuration between database and entities, and to have relationships among them. Also holds Context class for applying all configurations
* Domain layer - holds all entities for the domanin
* Application layer - holds interfaces for all commands and queries in project. That allows a programmer to build the app independently of any implementation logic
* Implementation layer - holds classes that implements logic with every command and query in project. Every command or query extends interfaces built in Application Layer.
 Also in implementation layer has Validation rules-"FLUENT VALIDATOR" for some CRUD operations. 
 beside Validation exists Profiles that help AutoMapper
* Api layer - contains Controller which execute commands and queries based on ther implementation. Also controllers return appropriate status codes for each operation

## Information and implementation
* Code First approach in EntityFramework ![Diagram of DataBase](https://i.postimg.cc/TwJSSKLJ/baza.png)
* Dto - is used for transferring objects between server and client side
* Automapping Entity and Dto classes
* DependencyInjection packages and container
* JWT Bearer type of authorization with TOKEN
* Server side validation for every command that affects DataBase using FluentValidation Package
* Every Get query can be searched by their attributes and has pagination
* Each time when manager registers user, Welcome EMAIL is sent to the user
* Granulation of privileges are in UserUseCases table. According to this fact each user is connected with each command/query
* Logs every action of the user in system. Actions are tracked and recorded in database with the most important information like(id,name,action)
 
![Diagram of DataBase](https://i.postimg.cc/TwJSSKLJ/baza.png)
