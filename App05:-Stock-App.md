## Program Design
### UML: Case Diagram
![UML: Use Case Diagram]()








### UML: Class Diagram
![UML: Class Diagram]()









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
| 15 | Sell Product<br/>(-ve quantity) | id = 112,<br/> quantity = -2 | Error Message | Error Message |  |   
| 16 | Search Product | name = "violin" | 4 Product Listed |  | |
| 17 | Low Stock | amount = 2 | 3 Products Listed |  | |

![Tests 1 to 7.txt]()
![Tests 8 to 17.txt]()

# Evaluation

