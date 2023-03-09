# York and Co. Pharmacy Management System

The pharmacy system is used to maintain information about a pharmacy’s inventory. It helps manage and keep track of various medications available at the pharmacy, including both prescription-based and over-the-counter medications. The system allows customers to have access to certain limited features of the inventory and their personal purchase history, so that important information is easily accessible to them.

## Build Instructions/Starting the Project

To execute the program, ensure you have the latest version of Java. Download the Iteration1ExecutableDemo.jar file and run it from your system.

## Login Credentials
### Owner / Dev / QA Team
```
username: 1111111111
password: 11111111
```

### Pharmacist
```
username: 1234567890 
password: 12345678
```

### (Fake) Patient
```
username: 1111122222
password: 11111222
```
## Medication Inventory

The stub database currently has 6 items that users can interact with in terms of displaying, adding, removing, and increasing/decreasing their quantities:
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

```
The only valid values users can input for Merchandise form and Merchandise Type are as follows:
Merchandise form: Liquid, Tablet
Merchandise type: Cough, Cold, Fever, Sinus
```
## Usage
* **Profiles**: There are three main user profiles, owner, pharmacist and patient. Some actions are restricted to the profile the users are logged into.

> Owner: has the maximum access, monitors the inventory and access the summary of sales. 

> Pharmacist: Both pharmacist and owner can search medication by their characteristics such as name, type and quantity. They can modify inventory information such as quantity, records orders made by patients and view all of their profiles with their information, purchase histories and the need for refills for their prescription.
**Pharmacists can add patients by setting the Username as the healthcard number and password as DateOfBirth in the format YYYYMMDD.** Checkers have been implemented to ensure the fields are integers.

> Patients: Patients can log into their own profiles to keep track of their medications. They can also search the inventory for over-the-counter medication. They can view a list of all the purchases they've made this system. 

* **User Authentication**: Users are able to enter certain credentials for them to be able to go past the login page. That is possible only when the username and password finds a match in the system database. Upon entering incorrect credentials, the application will output 'invalid username or password'.
* **Inventory**: Owners and pharmacists can add new medication, remove existing medication no longer carried and increase/decrease quantities of existing medication. Moreover, they can also search for any medication present in the inventory by their name or type. On the other hand, patients can only search for any OTC (over-the-counter) medication by their name or type.
* **Low-in-stock**: If a medication's quantity is less than 3, they're considered low in stock and on decreasing quantities for this medication, a notification is prompted about it being low in stock as a reminder to the owner/pharmacist to re-order more. 
## Display Screens
On starting the application, all users have the login screen:

![image](https://user-images.githubusercontent.com/108284512/217970161-40908bd5-6e17-41e2-8c16-bfec3c6de9cf.png)

The follow-up screen differs based on the credentials put in:
1. **Owner or Pharmacist credentials**: 

![image](https://user-images.githubusercontent.com/108284512/217989624-81918046-b11a-4ef3-bf28-662f471fdd93.png)


Owner or pharmacist can search for medication based on their names or type. Additionally, they can modify details about the medication such as increasing/decreasing their names, type, form, quantity and price. They can also add or remove certain medications from the inventory list by clicking on Add or Remove. 

2. **Patient**:

![image](https://user-images.githubusercontent.com/108284512/217989655-0c1ba092-7d55-4139-9940-675a4833712e.png)

Patients have a more limited UI where they can only search for OTC medication based on their names or type