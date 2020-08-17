![](<img src="images/UseCaseDiagramG8.png">)
                                        
                                      Use Case Diagram


 

Visual Paradigm Diagram Tool

                                            Use Case Scenarios

1.Use Case Title:  Creating New Customer (SignUp)

Actor:  NewCustomer & Admin

Scenario/Description:  
I.	New Customers will have to enter Name, username, Address, Phone, Email, Password.
II.	Admin will have the Authentication of the data provided.
III.	The Database will be updated with the customers information.
 
Exception:  
I.	Page Not found
II.	Error in loading in Database

Precondition:  
             Homepage to URL of SignUp

Post Condition:

1.	Successful:  Customer added to the database successfully.
2.	Unsuccessful: Exception message and not loading.
3.	Exception: The frame gets stuck.



2.Use Case Title:  Login

Actor: RegisteredCustomer & Admin

Scenario/Description:
I.	Enter Email and password
II.	Checking Id and password
III.	Admin authentication
 
Exception:
I.	Page Not found
II.	Error in loading in Database


Precondition:
           Login/SignIn URL link

Post Condition:

1.	Successful:  Logged in to the website and other pages loads
2.	Unsuccessful: Stays in the Homepage
3.	Exception: Database not found




3.Use Case Title:  Viewing Items in the site

Actor: RegisteredCustomer

Scenario/Description:

I.	This will take the user to the list of items they can buy.
II.	Available products, Search will be included
III.	Add to cart button will be extended to cart
IV.	The admin will have the information about the stock left.

Exception:
I.	Product not added to cart.
II.	The Items got out of Stock.
III.	Not accepting the Orders

Precondition: 
Need to be registered and connected to the ViewItems page.

Post Condition:

1.	Successful: The pages are loading fine.
2.	Unsuccessful: Error Message.
3.	Exception: The page is not working.



4.Use Case Title:   Products to be added in Cart

Actor: RegisteredCustomer

Scenario/Description:
I.	Cart will be extended from the ViewItems 
II.	Things added in cart will be loaded in Orders
III.	Customers can Update or delete items from cart.
IV.	Checkout will be extended to Billing

Exception:
I.	Items cannot be added to the cart
II.	Payment information missing


Precondition:
Orders will be loaded from cart.

Post Condition:

1.	Successful: Items can be successfully added or deleted to the cart
2.	Unsuccessful: Items couldn’t be added.
3.	Exception: directed to checkout and the cart crashed




5.Use Case Title:  Products Order and Billing

Actor: RegisteredCustomer & Admin

Scenario/Description:
I.	The order taken is uploaded 
II.	The admin can get excess to the complete order
III.	Customers selecting the Items will have to choose method of payment
IV.	An email confirmation and Digital receipt of the order will be sent to the customer.

Exception: 
I.	Payment information couldn’t be connected. 
II.	The order gets cancelled.

Precondition:
Products directed from cart to order page and extends to checkout.

Post Condition:

1.	Successful: The order is completed and billing is prepared.
2.	Unsuccessful: The order couldn’t be completed.
3.	Exception: Out of stock and order information shows error




6.Use Case Title:  Games

Actor: RegisteredCustomer

Scenario/Description:
I.	Simple games
II.	The points earned will be recorded
III.	The scores are taken as reward points which can give some discounts in the billing.

Exception:
Malware dysfunction inside the game file.

Precondition:
The customer needs to be registered. 

Post Condition:
1.	Successful: The game can be played 
2.	Unsuccessful: The resolution doesn’t match the device its played on
3.	Exception: Try Again

