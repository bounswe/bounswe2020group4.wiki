## About

This document is created for taking notes of Backend Team's meetings.
At the end of the meetings, we are updating this page according to our decisions.
Since our decisions might change again and again, this page will be completed at the end of the semester.

## Backend Developers

* [Mehmet Erdinç Oğuz](https://github.com/bounswe/bounswe2020group4/wiki/Mehmet-Erdinç-Oğuz)
* [Koray Cetin](https://github.com/bounswe/bounswe2020group4/wiki/Koray-Cetin)
* [M. Olcayto Türker](https://github.com/bounswe/bounswe2020group4/wiki/M.Olcayto-T%C3%BCrker)
* [Veli Can Ünal](https://github.com/bounswe/bounswe2020group4/wiki/Veli-Can-%C3%9Cnal)


## Databases


1. Product: 
- id
- image_url
- categories
- rating
- price
- original_price
- stock_value  { medium:1, large:5, blue: 3 }
- brand
- size
- color



2. Customer Info
- name
- address
- mail
- userid
- password

3. Vendor Info:
- name
- address
- mail
- vendorid

4. Get Lists: {name: id:}?
5. Like: 
- user_id
- product_id



6. Card Page:
- cartid
- date
7. Product-User
- userid
- productid
- orderid or cartid
- vendorid
- status
8. Order Data:
- orderId
- date
- Address
- Payment Info
9. Product- Customer -Comments : 
- User id
- Product id 
- Comment id
- Comment Text
10. Customer-Product-Vendor - Complaint:
- CustomerID
- ProductId



* Comment DB : commented, productid, userid,comment text, preference for name visibility,date


## Apis and Functionalities 

1. Product Service (Vendor) ---------  products
* Add Product?vendor_id&name&image_url&categories&price&originalPrice&brand&stock_count
status {succes: code:}
* Delete Product?product_id&vendor_id
* Update Product?product_id&name&image_url&categories&rating&price&original_price&brand&stock_count


2. Admin Service ----------- admins, messages, comments
* Admin auth?username&password
* Delete comment?comment_id
* Ban customer, vendor? customer_id | vendor_id

3. Account Service   ----------- customers, vendors

* Login
username/mail
password
-  response: user_id

* Signup
username
mail
password
if vendor: {long: lang:}
-  response: user_id
* Google Login
gmail
-  response: user_id
* Admin Login / Vendor Login
adminlogin?
login/vendor?(vendor_id | email)&password
-  response: vendor_id
* Forgot my password
e-mail
* Customer Info Update 
user_id&address&username

4. Product Service (Customer) ----------- products, carts, wishlists

* Add to cart
* Delete item from cart
* Get products?vendor_id
[{
name
id
image_url
categories
rating
price
original_price
vendor_rating
vendor_name
in_stock  ({size_1:true, size_1: false},)
brand

}]
* Get product?vendor_id ya da yok
name
id
image_url
categories
rating
price
original_price
vendor_name
in_stock  ({size_1:true, size_1: false},)
brand
vendor_rating
* Get Categories
[category, category]
* Get products?category
[{
id
image_url
categories
rating
price
original_price
stock_value  { medium:1, large:5, blue: 3 }
brand
size
color
vendor_name
vendor_rating
}]
* Get products?keyword
* Create a list

5. Interaction Service ---- comments, products, messages, logs

* Comment?product_id&user_id&comment
status
* Rate
product_id&user_id&rating
* Complaint
* Impression
* isLiked?user_id&product_id
is_liked: Boolean
* like
product_id&user_id
6. Checkout Service --- carts, orders, 

* Get product Info at card page
* Payment Info
* Cargo (We had only one cargo company in theory. We may not add this column)
* Order status
* Cancel order

## Tools
1. [AWS](https://aws.amazon.com/)
2. [Docker](https://www.docker.com/)
3. [MongoDB](https://www.mongodb.com/)
4. [Jenkins](https://www.jenkins.io/)
5. [Kubernetes](https://kubernetes.io/)

## Mail Senders
https://nodemailer.com/about/
https://mailchimp.com/pricing/
