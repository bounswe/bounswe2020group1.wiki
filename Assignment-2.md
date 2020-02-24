View the requirements [Requirements](https://drive.google.com/open?id=13x9b3NUEKt9i5whgynRdV6IOXH9uytBY)
# Table of Contents
* [1\. Functional Requirements](#1-Functional-Requirements)   
  * [1.1. Search Bar](#11-Search-Bar)
  * [1.2. Filtering](#12-Filtering)
  * [1.3. Sorting](#13-Sorting)
  * [1.4. Commenting on Products](#14-Commenting-on-Products)
  * [1.5. Rating Products](#15-Rating-Products)
  * [1.6. Categories](#16-Categories)
  * [1.7. Direct Messaging Between Customers and Vendors](#17-Direct-Messaging-Between-Customers-and-Vendors)
  * [1.8. Shopping Cart](#18-Shopping-Cart)
  * [1.9. List of Favorite Products](#19-List-of-Favorite-Products)
  * [1.10. Adding a Product](#110-Adding-a-Product)
  * [1.11. Distinguishability of Products](#111-Distinguishability-of-Products)
  * [1.12. User Profiles](#112-User-Profiles)
  * [1.13. Sign Up](#113-Sign-Up)
  * [1.14. Sign In](#114-Sign-In)
  * [1.15. Vendor Location](#115-Vendor-Location)
  * [1.16. E-Mail Verification](#116-E-Mail-Verification)
  * [1.17. Guest Users](#117-Guest-Users)
  * [1.18. Order Page](#118-Order-Page)
  * [1.19. Communication Between Vendors and Admins](#119-Communication-Between-Vendors-and-Admins)
* [2\. System Requirements](#2-System-Requirements)
  * [2.1. Semantic Search](#21-Semantic-Search)
  * [2.2. Notification System](#22-Notification-System)
  * [2.3. Recommendation System](#23-Recommendation-System)
  * [2.4. Native Web](#24-Native-Web)
  * [2.5. Native Mobile](#25-Native-Mobile)
  * [2.6. Deployability on a Remote or Local Server](#26-Deployability-on-a-Remote-or-Local-Server)
  * [2.7. Dockerizability](#27-Dockerizability)
  * [2.8. Security and Performance](#28-Security-and-Performance)
* [3\. Protocols and Ethical Issues](#3-Protocols-and-Ethical-Issues)
  * [3.1. W3C Activity Stream Protocol](#31-W3C-Activity-Stream-Protocol)
  * [3.2. W3C](#32-W3C)
  * [3.3. Ethical Considerations](#33-Ethical-Considerations)
# 1. Functional Requirements
### 1.1. Search Bar
* **1.1.1.** The system shall support search with keywords.
* **1.1.2.** The system shall support searching for products and vendors.
### 1.2. Filtering
* **1.2.1.** The users shall be able to filter the searched products based on:  
  * Average customer review of the product  
  * Price range of the product  
  * Vendor of the product  
  * Brand of the product
### 1.3. Sorting
* **1.3.1.** The users shall be able to sort the searched products based on:  
  * Best sellers  
  * Newest arrivals  
  * Prices  
  * Average customer reviews  
  * Number of comments  
  * Rating  
### 1.4. Commenting on Products
* **1.4.1.** The system shall give customers an opportunity to comment on products they have purchased. 
* **1.4.2.** Customers shall be able to read user comments about products.
* **1.4.3.** Customers shall be able to point out the pros and cons of a given product.
### 1.5. Rating Products
* **1.5.1.** Customers shall be able to review their products after a transaction has been completed.
* **1.5.2.** Customers shall be able to rate a product with a number of stars.
* **1.5.3.** Customers shall be able to see these rates when making a purchase decision.
### 1.6. Categories
* **1.6.1.** The system shall enable products with similar features to group.
* **1.6.2.** Only admin shall be able to manage product categories.
* **1.6.3.** Admin shall be able to add/delete/update product categories and subcategories.
* **1.6.4.** Added product shall have its category.
* **1.6.5.** The system shall support searching for products categorically.
### 1.7. Direct Messaging Between Customers and Vendors
* **1.7.1** Customers shall be able to message directly to vendors about their orders.
### 1.8. Shopping Cart 
* **1.8.1** Customers shall be able to add products to their shopping carts to order.
* **1.8.2** Customers shall be able to add and remove products from their shopping carts
### 1.9. List of Favorite Products
* **1.9.1** Customers shall be able to create a list of products they would like to keep an eye on.
* **1.9.2** Lists shall be private for each user.
* **1.9.3** Customers shall be able to create their lists.
* **1.9.4** Customers shall be able to delete their lists.
* **1.9.5** Customers shall be able to name their lists.
* **1.9.6** Customers shall be able to edit their lists.
### 1.10. Adding a Product  
* **1.10.1.** Only vendors shall add a product.  
* **1.10.2.** When adding a product vendor shall add the product with according categories.  
* **1.10.3.** Added product shall have price and payment options.  
* **1.10.4.** Added product shall have its description and details.  
### 1.11. Distinguishability of Products  
* **1.11.1.** Each added product shall have a unique id.  
* **1.11.2.** Two products are considered different iff any of the following is different:  
  * Names of the products  
  * Vendors of the products  
  * Categories of the products  
### 1.12. User Profiles
* **1.12.1.** Users required to have a set of information according to account type.   
* **1.12.2.** Users shall be able to edit their own informations using authentication.
* **1.12.3.** Using profile pages, one shall be able to see corresponding user's comments.
* **1.12.4.** In vendor user profiles, one shall be able to see products of that vendor.
* **1.12.5.** Each vendor shall have a rating voted by customers.
* **1.12.6.** Customers shall have a shopping list where they can add items they want to buy.
### 1.13. Sign Up
* **1.13.1.** Users can register to the system with their email and username via creating a password.
* **1.13.2.** Users can register to the system using their Google account.
* **1.13.3.** Users should provide the information about whether they are a vendor or a customer.
* **1.13.4.** Vendor users also should provide their IBAN number to the system.
* **1.13.5.** A verification email should be sent to provided email address to complete the registration. 
### 1.14. Sign In
* **1.14.1.** Already registered users should be able to sign in with their email and password.
* **1.14.2.** Already registered users should be able to sign in via Google account.
* **1.14.3.** Users should be able to reset their passwords in case they forget it.
### 1.15. Vendor Location
* **1.15.1.** Vendor users are expected to specify the location of their store through Google Maps in registration.
### 1.16. E-Mail Verification
* **1.16.1.** For registration, e-mail shall be valid and unique for each user.
* **1.16.2.** For e-mail verification, a link shall be sent to the users' e-mail account. Users shall be able to validate their e-mail addresses by visiting the link.
### 1.17. Guest Users
* **1.17.1.** Guests shall be able to search for products
* **1.17.2.** Guests shall be able to view the price of a product, but shall not be able to add them to their lists or carts.
* **1.17.3.** Guests shall be able to read user comments about products.
### 1.18. Order Page
* **1.18.1** Customers and shall see the status of their active and delivered orders.
* **1.18.2** Status of the orders shall include sufficient information such as but not limited to order date, product price, cargo information and delivery date.
* **1.18.3** Customers should be able to cancel their active orders.
* **1.18.4** Vendors should be able to cancel their orders during processing stage.
* **1.18.5** Customers should be able to return their delivered orders.
* **1.18.6** Customers shall see the total amount of money they spent on the platform considering cancelled and returned orders.
### 1.19. Communication Between Vendors and Admins
* **1.19.1** Vendors should be able to communicate with admins about a certain product.
* **1.19.1** Vendors should be able to communicate with admins about a certain order.
# 2. System Requirements
### 2.1. Semantic Search
* **2.1.1.** System shall provide searching for products, categories and vendors.
* **2.1.2.** System shall support semantic search based on the context of information, variation of words, synonyms and concept matching.
* **2.1.3.** System shall sort products in search results by rating of products.(see 1.5)
### 2.2. Notification System
* **2.2.1.** Sellers get a notification when they sold a product.
* **2.2.2.** The system give suggestions to customers about new products.
### 2.3. Recommendation System
* **2.3.1.** People can comment below a product.
* **2.3.2.** This recommendation gives feedback to other users.
### 2.4. Native Web
* **2.4.1.** The application shall be available as a native web site in browsers.
* **2.4.2.** Users can reach a product by URL.
### 2.5. Native Mobile
* **2.5.1.** The application shall be available as a native mobile application on Android.
* **2.5.2.** The application should not be available as a hybrid application.
### 2.6. Deployability on a Remote or Local Server
* **2.6.1.** The application should be deployable on a remote and manually configurable server.
### 2.7. Dockerizability
* **2.7.1.** The application shall be dockerized, in order to make the development and deployment process easier.
### 2.8. Security and Performance
* **2.8.1.** The system should respond up to 1000 users without crash.
* **2.8.2.** The system should respond to each user in less than 2 seconds.
* **2.8.3.** The system should use HTTPS protocol to transfer encrypted data over the web.
* **2.8.4.** To ensure that sensitive information should be unreadable to everyone but destinationserver, system should use SSL Certificates.
* **2.8.5.** To quickly identify potential hacking activity the website should be monitored periodically.
* **2.8.6.** The system should be secure against SQL injection and cross-site scripting.
* **2.8.7.** The system should regularly scan for malware.
* **2.8.8.** The system should ask for CVV number for payment.
# 3. Protocols and Ethical Issues
### 3.1. W3C Activity Stream Protocol
### 3.2. W3C
* **3.1.1.** The system should follow the standards of Wide Web Consartium.
### 3.3. Ethical Considerations
* **3.3.1.** Personal data should be processed in a manner that ensures GDPR and KVKKrequirements.
* **3.3.2.** The system should seek, consent to use personal data in research.