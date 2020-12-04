## Program Design
### UML: Case Diagram
![UML: Use Case Diagram](https://github.com/Tomkat3370/KateGordon-BlueJApps/blob/master/app05-stock/App05%20Case%20Diagram%20UML.jpg)

### UML: Class Diagram
![UML: Class Diagram](https://github.com/Tomkat3370/KateGordon-BlueJApps/blob/master/app05-stock/App05%20Class%20Diagram%20UML.jpg)

## Testing
### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Product | id = 110,<br/> Name = "Stentor Violin" | Product added | Product added | |
| 02 | Add Product | id = 111,<br/> Name = "Archer Cello" | Product added | Product added | |
| 03 | Add Product | id = 112,<br/> Name = "Stentor Cello" | Product added | Product added | |
| 04 | Add Product | id = 113,<br/> Name = "Fusion Drum Kit" | Product added | Product added | |
| 05 | Add Product | id = 114,<br/> Name = "Pearl Drum Kit" | Product added | Product added | |
| 06a | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message | Error Message "ID already exists,<br/>Please enter a new ID number" | Unnecessary coding<br/>leading to a second message |
| 06b | Add Product<br/>(duplicate ID) | id = 103,<br/> name = "New Product" | Error Message | Error Message | coding error corrected |
| 07a | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Product added with<br/>no product name | method to check ID and name entered needed |
| 07b | Add Product<br/>(blank name) | id = 116,<br/> name = "" | Error Message | Error message | check method added |
| 08a | Remove Product | id = 109| Product removed | Product removed | no success/failed message |
| 08b | Remove Product | id = 109| Product removed | Product removed | success message added |
| 09 | Remove Product<br/>(invalid ID) | id = 203| Error Message | Error Message | |
| 10 | Print All Products | Print Chosen | 4 products listed | 8 products listed | 8 products in the product list |
| 11 | Deliver Product | id = 100,<br/> amount = 8 | quantity = 8 | quantity = 8 | |
| 12 | Deliver Product<br/>(-ve amount) | id = 102,<br/>amount = -4 | Error Message | Error Message | |
| 13 | Sell Product | id = 100,<br/> amount = 2 | quantity = 6 | quantity = 6 | |   
| 14 | Sell Product<br/>(> stock) | id = 100,<br/> amount = 10 | quantity = 0 | quantity = 0 | message to tell user<br/>not enough stock|
| 15a | Sell Product<br/>(-ve quantity) | id = 100,<br/> quantity = -2 | Error Message | Error Message | added amount to stock level<br/>coding error |    
| 15b | Sell Product<br/>(-ve quantity) | id = 100,<br/> quantity = -2 | Error Message | Error Message | coding error corrected |   
| 16a | Search Product | name = "violin" | 4 Product Listed | 4 products listed | not found error message printed<br/>for all products between<br/>relevant products |
| 16b | Search Product | name = "violin" | 4 Product Listed | Exception Occurred | Debugging required, unsure of problem/correction |
| 16c | Search Product | name = "violin" | 4 Product Listed | 4 Product Returned | Debugged and ID Constants added |
| 17 | Low Stock | amount = 2 | 9 Products Listed | 9 Products Listed | all products had low stock|

[Tests 1 to 7.txt](https://github.com/Tomkat3370/KateGordon-BlueJApps/blob/master/app05-stock/App05%20Tests%201%20to%207.txt)

[Tests 8 to 17.txt](https://github.com/Tomkat3370/KateGordon-BlueJApps/blob/master/app05-stock/App05%20Tests%208%20to%2017.txt)

[Tests debugging and corrections](https://github.com/Tomkat3370/KateGordon-BlueJApps/blob/master/app05-stock/App05%20Tests%20Debugging%20and%20fixing%20errors)

# Evaluation
* No "create", "save" or "open" file options, which means the stock list 
  must be restocked from 0 for all products and any additional products 
  added must be readded each time the program is run.
* There is a lot of repetitive coding within this application, which is 
  not ideal.
* The UI doesn't allow for spelling mistakes, simply prints out an error 
  message. a similarity match with "did you mean_____" and a yes and no 
  answer function would solve this.
* There is no check before adding or removing products, a return of what 
  the user entered and a yes or no answer function to complete or cancel 
  the selected choice.
* The classes communicate well with each other.
* The program runs smoothly, where there are no coding problems or blueJ 
  bugs.
* No automation for restock
* Key elements missing from black-box testing, including restock, 
  rename, find product by ID, and quit functions.
* No generic cancel or return to menu options, should you enter the 
  incorrect menu choice.
* Semi-obsolete Class (StockDemo), only used to house the initial 
  stocklist, and search method.
