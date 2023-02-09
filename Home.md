# York and Co. Pharmacy Management System

The pharmacy system is used to maintain information about a pharmacy’s inventory. It helps manage and keep track of various medications available at the pharmacy, including both prescription-based and over-the-counter medications. The system allows customers to have access to certain limited features of the inventory and their personal purchase history, so that important information is easily accessible to them.

## Build Instructions/Starting the Project
1. Clone the repository 

`git clone https://github.com/jewbe22/EECS3311-project-group8.git`

2. Go to project directory and run pharmacyAppMain.java on your IDE
## Login Credentials
### Owner
```
username: 1111111111
password: 11111111
```

### Pharmacist
```
username: 1234567890 
password: 12345678
```

### Patient
```
username: 1111122222
password: 11111222
```
## Medication Inventory

The stub database currently has 6 items that users can interact with in terms of adding, removing, increasing/decreasing their quantities:
```
Name: Advil
Quantity: 10
Price: 5.00
Type: Cold
Form: Liquid
OTC: true
```
```
Name: Tylenol
Quantity: 5
Price: 8.00
Type: Fever
Form: Tablet
OTC: true
```
```
Name: Advil
Quantity: 10
Price: 5.00
Type: Cold
Form: Tablet
OTC: true
```
```
Name: Tylenol
Quantity: 5
Price: 5.00
Type: Cold
Form: Liquid
OTC: true
```
```
Name: Pill1
Quantity: 10
Price: 5.00
Type: Cold
Form: Liquid
OTC: false
```
```
Name: Pill2
Quantity: 10
Price: 5.00
Type: Fever
Form: Tablet
OTC: false
```
## Usage
* **Profiles**: There are three main user profiles, owner, pharmacist and patient. Some actions are restricted to the profile the users are logged into.

> Owner: has the maximum access, monitors the inventory and access the summary of sales. 

> Pharmacist: Both pharmacist and owner can search medication by their characteristics such as name, type and quantity. They can modify inventory information such as quantity, records orders made by patients and view all of their profiles with their information, purchase histories and the need for refills for their prescription.

> Patients: Patients can log into their own profiles to keep track of their medications. They can also search the inventory for over-the-counter medication. They can view a list of all the purchases they've made this system. 

* **User Authentication**: Users are able to enter certain credentials for them to be able to go past the login page. That is possible only when the username and password finds a match in the system database. Upon entering incorrect credentials, the application will output 'invalid username or password'.
* **Inventory**: Pharmacists and owners can add, remove and search through the inventory. They can increase and decrease quantities of existing medication. Moreover, for instances when the pharmacy no longer carries a medication, they can also remove them by their type or name. 
* **Low-in-stock**: If a medication's quantity is less than 3, they're considered low in stock and on searching for this medication, a notification is prompted about it being low in stock. 
