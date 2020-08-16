[Overleaf SRS from Google drive](https://drive.google.com/file/d/1qUfXpPyv_y1nC3an4L7TjTqPWd8EQ1Cz/view?usp=sharing)
<br/>
[Overleaf SRS](https://www.overleaf.com/project/5f2a11fefe587b0001857ecd)

# 1.	INTRODUCTION

## 1.1	Purpose: 
The purpose of this project is to build an e-commerce website for an online shop. We will be creating a beautiful UI from which the user may explore the items in the shop and select the preferred items easily. On the client-side, the website will have a dashboard where the owner can control the orders and products within their convenience. 

## 1.2	Intended audience:
The SRS will be available to the developers and the project managers only. Testers have no use for it as the minor deployment issues which may arise, can be solved by the developers themselves. This is a simple website and there’s not much complexity with it. 

## 1.3	Intended Use
The functional requirements of the SRS, i.e. the user stories, will be used collected by the project managers and used by the developers to build the web apps. It will help the developers to understand what the requirements of the client are and build accordingly.
The non-functional requirements of the SRS i.e. the quality, safety, and performance of the website are less important for this project as the targeted users are only local and the expected traffic is also low. Nonetheless, the developers may test the basic non-functional before and after deploying the website.

## 1.4	Product Scope
The website will be built with a Django framework and on the frontend, we will be using simple HTML5, CSS, and JS. In production and to create a website for a universal purpose, there are many complexities involved. Since it is a small demo project and also targeted to the local audience, it is going to be a fairly simple website. The local client will be greatly benefitted as it will help to organize and secure the business. It will also allow greater growth opportunities for the business as a well-structured website can be attractive and easy to promote in ads. 

# 2.	OVERALL DESCRIPTION
## 2.1 User classes and user characteristics:
Users of the system should be able to retrieve product information with the product details along with its price. The system will support two types of user privileges, Customer, and Administration. Customers will have access to customer functions, and the admins will have access to both customer and management functions.
	Customers can
	Explore the website
	Signup to create an account and login
	Logged-in users can add items to cart and proceed to buy by entering their shipping address and billing info.
The administration will have management functionalities:
	Customer Functions
• Check and Update the customer Database
• Get all order notifications
• access to all the order details
	Administrative
• Add/Delete a product order 
• Add a new product
• Update prices
• Update new options and developments of the system
• Calculate Overall sales  

## 2.2 User needs:
	Easy to use: User-friendly UI, so it will be easily accessible with simpler buttons and less information. A full description of the product will be given if the user needs details of the product.   

## 2.3 Operating environment:
	To access the website, one needs access to login or register themselves using a browser from their Personal computers or a mobile device. 

## 2.4 Constraints:
	Technology Constraints: The Proposed e-commerce website will be implemented with HTML, CSS, and Bootstrap for the front-end design. And python and Django will be used for Back end. 
Interface Constraints: Since this is a web-based application so it should work on major browsers like Google Chrome, Mozilla Firefox, and Opera.
Safety and Security Constraints: Since the website is intended for the authentication users only, so anonymous person should not be able to access and operate over the user data.

## 2.5 Assumptions:

~It is assumed that the design will work correctly with the third-party operating system and the developed software.
~The user has some knowledge of using a browser.

# 3.	REQUIREMENTS
## 3.1 Functional Requirements:
### i.	As a user
<br/>I want to login/signup and enter shipping address
<br/>So that, I can access the site and shop for products and get registered as well.
<br/>Confirmation/Acceptance:
<br/>•	Input a unique Username and Password.
<br/>•	If the input is correct then a confirmation message should be sent and a welcome homepage comes in.
<br/>•	If the required information is not in the websites database system the user can be redirected to forgot password or signup page to add the information manually.
<br/>•	(For registration) Input Full Name, Date of Birth, Address, Contact number, Email Address.
<br/>•	Notification will be sent to the mail address for Identification.
<br/>•	Add username which would automatically send some suggestions and exception message if a similar username exists.
<br/>•	For the shipping address, user must enter full address where products will be shipped.

### ii.	As a user 
<br/>I want to keep track of my cart
<br/>So that, I can add/delete/see items that I want to buy before paying
<br/>Confirmation/Acceptance:
<br/>•	User can select items from the available options.
<br/>•	User can then view cart to see all the selected items.
<br/>•	Users can also update/delete items and amount from the cart page.
<br/>•	Price of each item also given in cart page.

### iii.	As a user
<br/>I want to see the total sum of products
<br/>So that, decide whether to continue with the purchase of the product/s
<br/>Confirmation/Acceptance:
<br/>•	User can see the final price before proceeding to pay.
<br/>•	On the cart page, users can also see the number of items selected for purchase.
<br/>•	User can see an updated total price with the addition/removal of a greater number of the same items on the cart page.
<br/>•	User can continue to the billing section and shipping address while seeing the final price of the cart. 

### iv.	As a user
<br/>I want to see available products
<br/>So that, I know if the product or the amount of product that I want to select is available
<br/>Confirmation/Acceptance:
<br/>•	Users can see the number of products that they are ordering.
<br/>•	Users will get a notification message if they try to order more than what is in stock.
<br/>•	Users cannot order items that are not in stock.

### v.	As a user
<br/>I want to set my billing information
<br/>So that I can complete the product delivery by completing payment
<br/>Confirmation/Acceptance:
<br/>•	User chooses method of payment from selected options.
<br/>•	User inputs payment details.
<br/>•	User completes payment.
<br/>•	User receives an email confirmation and a digital receipt.

### vi.	As a user
<br/>I want to play a game on this website
<br/>So that I can get earn reward points and avail discounts while shopping
<br/>Confirmation/Acceptance:
<br/>•	User chooses a game to play.
<br/>•	User reaches a certain milestone of the score.
<br/>•	User earns reward points.
<br/>•	Certain amount of reward points get the user some discount while shopping on the site.

## 3.2 Non-Functional requirements:
•	Security: It must be taken care of to prevent fraudulent or unauthorized access.
•	Privacy: Restrictions on certain grounds of user authorization.
•	Scalability and performance: Since Django is highly scalable, these factors are taken well care of in case the website is largely commercialized.
•	Compatibility: The website is made compatible with all web and mobile browsers.


Since this is a small local demo project, there are not many non-functional requirements to be taken care of.



