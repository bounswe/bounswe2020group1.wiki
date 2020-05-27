## http://52.20.110.175:5000/

The functionality of our practice app is as follows: 

A user can add a product or list all the products already exists. He or she can also view the product details and comments about a product on a separate page. The price of the products can be viewed in different currencies on the product details page.


# API documentation

### / product / < product-id > 

The URL is used to list the informations of the product with the given product id

METHOD: GET

Sample query: http://52.20.110.175:5000/product/3

### / product / < product-id >

The URL is also used to make comments about the corresponding product using the POST method (comment form in the page).

METHOD: POST

<img width="415" alt="t1" src="https://user-images.githubusercontent.com/44061548/83031550-5d7ace80-a03d-11ea-8216-44fa0f258304.PNG">



Sample query: http://52.20.110.175:5000/product/2

*Send the request with a form that contains corresponding parameters




### /createproduct 
Create product command redirects you to the product adding page which consists of a form to be filled with product info.

METHOD: POST

<img width="417" alt="t2" src="https://user-images.githubusercontent.com/44061548/83031762-a5015a80-a03d-11ea-98ce-773f31f8a641.PNG">
	
Sample query: http://52.20.110.175:5000/createproduct

*Send the request with a form that contains corresponding parameters

### /search

Search endpoint is used to list the products whose names contains the provided keyword or a semantically close word to the keyword . The searched products are listed in the main page. 

Method: GET

<img width="420" alt="t3" src="https://user-images.githubusercontent.com/44061548/83031960-e4c84200-a03d-11ea-84c3-93d4da6062f9.PNG"> 

http://52.20.110.175:5000/search?keyword=book&json=True

http://52.20.110.175:5000/search?keyword=shoe

