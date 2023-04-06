# York and Co. Pharmacy Management System

The pharmacy system is used to maintain information about a pharmacy’s inventory. It helps manage and keep track of various medications available at the pharmacy, including both prescription-based (Rx) and over-the-counter (OTC) medications. The system allows customers to have access to certain limited features of the inventory and their personal purchase history, so that important information is easily accessible to them.

## Build Instructions/Starting the Project

To execute the program, ensure you have the latest version of Java installed/downloaded. Download the Iteration2ExecutableDemo.jar file and run it from your system.
**For our SQL Database to work, please ensure you have MySQL Workbench 8.0 CE installed. **

Go to our repository's main page, click the "database" folder and open/download SQLScript.txt. Copy the content of SQLScript.txt into the query and click 'execute':

<img width="620" alt="image" src="https://user-images.githubusercontent.com/108284512/223934659-bc6b6743-710c-4952-9689-a3a6c26f106f.png">

The tables used in our project should all be loaded and ready to be run.

## Login Credentials
### Owner / Dev / QA Team / TA
```
username: 1111
password: 1111
```

### Pharmacist
```
username: 1234 
password: 1234
```

### (Fake) Patient
```
username: 1111122222
password: 19990101
```
## Medication Inventory

The stub database currently has 7 items that users can interact with in terms of displaying, adding, removing, and increasing/decreasing their quantities:
```
Name: ADVIL
Quantity: 10
Price: 5.00
Type: COLD
Form: LIQUID
OTC: TRUE
```
```
Name: TYLENOL
Quantity: 5
Price: 8.00
Type: FEVER
Form: TABLET
OTC: TRUE
```
```
Name: ADVIL
Quantity: 10
Price: 5.00
Type: COLD
Form: TABLET
OTC: TRUE
```
```
Name: TYLENOL
Quantity: 5
Price: 5.00
Type: COLD
Form: LIQUID
OTC: TRUE
```
```
Name: PILL1
Quantity: 10
Price: 5.00
Type: COLD
Form: LIQUID
OTC: FALSE
```
```
Name: PILL2
Quantity: 10
Price: 5.00
Type: FEVER
Form: TABLET
OTC: FALSE
```
```
Name: TEST (DO NOT TOUCH)
Quantity: 10000
Price: 10.00
Type: COLD
Form: LIQUID
OTC: FALSE
```

```
The only valid values users can input for Merchandise form and Merchandise Type are as follows:
Merchandise form: Liquid, Tablet
Merchandise type: Cough, Cold, Fever, Sinus
```
## Usage
* **Profiles**: There are three main user profiles, owner, pharmacist and patient. Some actions are restricted to the profile the users are logged into. (Note for TAs: In order to see and experience all features, please login as an Owner as well as a Patient)

> Owner: has the maximum access because has access to the summary of sales ("See Report" button); can search medication by their name and type and sort medication by name, quantity and price; can modify inventory quantity, description, name and price, and can add or delete medications; can record OTC orders and refills for Rx medications made by patients; can add Rx forms into the system for patients; can view all patient profiles with their information, purchase histories and the remaining refills for their prescription forms; can add patients by setting the Username as the healthcard number and password as DateOfBirth in the format YYYYMMDD by choosing the correct DOB from calendar.**(Once a patient has been successfully added, a patient can log in with these credentials)** 

> Pharmacist: Same capabilities as Owner (see list above), minus access to the summary of sales ("See Report" button). Also does not have access to the "Total Spent" value for how much a patient has spent at the pharmacy in the "See Orders" button.

> Patients: Patients can log into their own profiles to keep track of their medications. They can also search the inventory for Over-The-Counter medication by name and type. They can view a list of all the purchases they've made in this system and see the refills left for all their prescription forms. 

* **Non profile users**: users who do not have profiles are considered Guests. They can search Over-The-Counter medication by their name and type and sort medication by name, quantity and price.
* **User Authentication**: Users are able to enter certain credentials for them to be able to go past the login page. That is possible only when the username and password finds a match in the system database. Upon entering incorrect credentials, the application will output 'invalid username or password'.
* **Inventory**: Owners and pharmacists can add new medication, remove existing medication no longer carried, increase/decrease quantities of existing medication and modify the name, price or description of an existing medication. Moreover, they can also search for any medication present in the inventory by their name or type. On the other hand, patients can only search for any OTC (over-the-counter) medication by their name or type. 

> *Note: We have added two important restrictions on the inventory. 

>  #1: It is impossible to add a medication that already exists in the inventory (same medication has been described as Names, Forms, Types and isOTC being equal). An error message is displayed to notify admins when a medication has not been added because it already exists in inventory. This is the case for modifying the name of a medication as well. 

>  #2: When a medication is deleted, it isn't truly deleted from the database, but its turned into an invalid medication. We have done this because it is important to keep track of orders related to deleted medications (foreign key relationship) and because if an admin deletes a medication by accident and wants to add it again, it will reappear with the same medication ID (will turn back to valid) and not as a new medication with a new medication ID.
* **Low-in-stock**: If a medication's quantity is less than or equal to 3, they're considered low in stock and on decreasing quantities for this medication, a notification is prompted about it being low in stock as a reminder to the owner/pharmacist to re-order more. The same notification is prompted upon adding an OTC or Rx order/refill to the system.
## Display Screens
On starting the application, users are prompted to enter their sql password (We have added this so our QA team, our TAs and the professor do not need to modify the code in order to run the app and can instead simply run the jar file we provided):

<img width="290" alt="image" src="https://user-images.githubusercontent.com/108284512/223931769-fa868a3a-4523-4798-aac9-0d842959dba0.png">

After inputting their SQL password, the users are navigated to a generic screen, visible to all user profiles and guests, who do not have user profiles. It contains the list of Over-The-Counter Medications. The list can be searched based off their Name and type and sorted based off their name, available quantity and price.
Guests can use searching and sorting features on this screen without the need of creating a user profile. To sort, please click on the "Name" header to sort alphabetically, "Qty" header to sort by quantity and the "Price" header to sort by price. Guests can also see descriptions of medications by double clicking the interested medication row.

![image](https://user-images.githubusercontent.com/119270375/230223711-a89bf1ec-353e-44bd-9abd-c83a811109f3.png)


Users can then login to their profiles as one of the following:


<img width="447" alt="image" src="https://user-images.githubusercontent.com/108284512/223932692-f0adde00-a56b-4f06-b859-3e2edd937b23.png">

1. **Owner**:

_The following screen is Owner's home screen._

![owner](https://user-images.githubusercontent.com/119270375/230222857-e6d4a877-fbbd-4111-8ad9-1cdcfe269f68.JPG)

Owner ad Pharmacist have similar functionalities, except "See Report" function. Only Owner can see sales report. By clicking the "See Report" button, Owner can see Revenue, Profit, list of orders made and sales history for each medication.

![salesReport](https://user-images.githubusercontent.com/119270375/230223371-e3206569-6f99-439b-b0bf-555c7441b991.JPG)

Owner can see orders of each patient and total amount spent of that specific patient by clicking "See Orders". Below is a "See Orders" screen for patient with HealthCard# 1111122222 from Owner login. Pharmacists do not have "Total spent" shown.

![image](https://user-images.githubusercontent.com/119270375/230270740-bc863952-e894-405a-a3dc-94ec2e3349ca.png)



2. **Pharmacist**: 

_The following screen is Pharmacist's home screen. **All the features in this screen are identical to the Owner's screen, except those differences stated above**_

![pharmacist](https://user-images.githubusercontent.com/119270375/230223063-241f2407-4b9c-4f6e-843e-a3c5845d4d58.JPG)


Owner or pharmacist have the following functionalities for **inventory management**:

-Search for medication, both OTC and Prescription, based on their names or type. 

-Add or remove certain medications from the inventory list by clicking on "Add" or "Delete". 

-Increase/ decrease medication quantities by clicking on "Increase" or "Decrease" buttons.

-Modify details about the medication such as changing their names, description and price. 

<img width="526" alt="image" src="https://user-images.githubusercontent.com/108284512/223933710-43ad9baf-aad8-4644-8d0b-7cbd33972572.png">


Owner or pharmacist have the following functionalities for **adding orders/prescriptions/refills**: 

-Add a new OTC order: click "Add Order/Refill" button. In the next screen, fill out HealthCard#, Merchandise ID and quantity bought, then click "Add OTC Order" button. Quantity bought must be greater than 0. Once add order is successful, please click "Refresh" to see the updated quantities in the inventory.

-Add a new prescription form: click "Add Rx Form" button. In the next screen, fill out HealthCard#, Merchandise ID and Prescribed Refills, then click "Add prescription form". Prescribed refills must be greater than 0.

-Add a refills order: click "Add Order/Refill" button. In the next screen, fill out HealthCard#, Merchandise ID and quantity bought, then click "Give refill for a prescription" button. Quantity bought must be greater than 0 and Prescription Form with matching HealthCard# and Merchandise ID must already exist in the system (also must have enough refills). Once add refill is successful, please click "Refresh" to see the updated quantities in the inventory.

Screen for add orders/ refills as below:

![addOrder](https://user-images.githubusercontent.com/119270375/230223344-77c40ec8-7718-41fd-a6bd-1fccade1864d.JPG)

Screen for add prescription forms as below:

![image](https://user-images.githubusercontent.com/119270375/230223918-df6e0d4d-cf75-4f66-86dd-8689edc095c5.png)


Once an order or refills has been successfully added, to view updated medication quantity, click 'Refresh'.




Owner or pharmacist have the following functionalities for **patients management**: 

-Add new patient by inputting required information.

-Search patients by FirstName, LastName, FullName.

-Modify patient information by filling out Healthcard# and information to be updatted.

![addPatient](https://user-images.githubusercontent.com/119270375/230223303-340c2111-6e48-4256-a793-7f30351d903d.JPG)

3. **Patient**:

_The following screen is Patient's home screen._

![patient](https://user-images.githubusercontent.com/119270375/230223102-05ef7388-ad71-4004-a89e-a78cca0c3c50.JPG)

Patients have the following functionalities:

-Search for OTC medication based on their names or type

-Sort OTC medication based on their name, available quantity and price

-See their own purchase history for OTC and Rx medication with total spent amount

-See the remaining prescription refills

-See their own profile

## Highlights on major changes 

**Major changes in iteration 3**

-Converting health card numbers and phone numbers from integers to longs to allow for 10 digit long inputs.

-Price shows 2-digit decimals.

-Owner and pharmacist credentials to be 4 digits long to avoid potential overlap with patient 10-digits usernames.

-JDatePicker calendar is added, instead of admins manually entering a patient’s birth date as YYYYMMDD format.

-A restocking reminder pops up even when an order is made and causes the quantity of that medication to go below 3. 

-Separated screens for adding prescription forms and adding refills. Prescriptions forms must be added first using a separate button/screen, and only after this form, refill orders for that medication can be made.

-Organized exception handling to take care of all edge cases/inputs from user.

**Refactoring tasks**

-Reduce duplicate methods in Owner, Pharmacist and Patient classes.

-Reduce size of large classes: 

* Create a new class called SortInventory to handle display/sorting methods for Inventory class, which significantly reduces size of the Inventory class.

* Break the large front-end DisplayInitialScreen class into smaller classes which contains methods responding to specific user's actions. This is to reduce size of the DisplayInitialScreen class and create better code organization.

-Reduce length of a main method in DisplayDescription and DisplayReport classes, where the method handles all tasks. This is done by dividing the method into different methods that handle corresponding functionalities.

## Unsolved Issues
- Due to the Integration tests in ListOfOrders.java that add and remove rows of orders and prescription forms from the "Orders" and "Prescriptions" tables in the database, this modifies/changes the _OrderNum_ primary key value that is originally autogenerated by MySQL. So, if you run the integration tests first and then, if you add orders to the system _after_ this, then when you click "See Report" (as an owner), some of the order numbers will be skipped (for example, _orderNum_ = 1 for first order, and then the next _orderNum_ = 5 for 'second' order). However, we believe that this is not a big/deep issue since it doesn't compromise any functionality of our system since _orderNum_ is only being used as a primary key and is only used in the display of "See Orders". The same problem occurs for _prescriptionNum_ in the "Prescriptions" table, but this variable isn't even used/displayed anywhere and it only affects the database.

## Notes

-(For the TAs): To run the Integration and Unit Tests without any exceptions, please change the password on EACH test file to your local SQL password. Also, please do not touch the "Test (DO NOT TOUCH)" medication with ID 7 as four of our integration tests (for the addRefill method tests in ListOfOrdersTest.java class) rely on this medication and its prescription form in their initial state.