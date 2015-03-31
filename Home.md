# Gas Fill Book

This program is a web application for filling scuba cylinders with various gases. It shall record all cylinder fillings. These recordings can be done by every user of the application. The application will provide an overview of all cylinder fillings and can be used for charging. It additionally provides support for gas blending. 

## Use Cases and Requirements

### Login and security
1. User shall log in with default password and forced to change it on first login.

### Cylinder management
2. User shall be able to select a registered cylinder to fill. Cylinders can be paired to twin sets.
3. User shall be able to fill registered cylinders of other club members. This can be done on own account or accounted to the cylinder owner.
4. User shall be able to fill a cylinder registered for the club.
5. A warning shall appear when a cylinder must to technical inspection (TÜV)

### Gas Blending
6. User shall be able to fill AIR with 230bar or 300bar.
7. User shall be able to fill Nitrox using overflow from Nx40 cascade cylinders.
8. User shall be able to fill Nitrox (usually > Nx40) and Trimix by partial pressure blending. Application shall include logic to calculate blending values.
9. User shall be able to fill Trimix using the gas mixing apparatus (Nardi mixer).

### Accounting
10. User shall be able to record all fillings. Fillings are stored in a DB. These data can be used for accounting.
11. User shall get an overview of his current account balance.

## Architecture
The application is designed to be executed as web application within an JEE 7 environment. Following tooling and standards will be used:

* Debian based Operating System (Raspbian)
* Oracle Java 8.0 runtime environment
* Full JEE7 compliant Application server (JBoss 8.2)
* Google Web Toolkit as user front-end technology
* Build system is maven (3.2) based
* Relational Database (MySQL)

![](https://github.com/oprobst/gasfillbook/blob/master/src/main/docu/Architectural_Overview.png)
 
## Frontend design

Here is a first scribble of the user front end:

![](https://github.com/oprobst/gasfillbook/blob/master/src/main/docu/First-Scribble-front-end.png)
 