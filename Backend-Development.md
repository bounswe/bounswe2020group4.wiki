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

* Product : Product name, Price, Discounted Price , Vendor name
* User Info : Name, Address?
* Vendor Info:
* Wishlist:
* Card Page:
* Order Data: Order status
* Product- Customer -Comments : 
* Customer-Product-Vendor - Complaint:


## Apis and Functionalities 

1. Product Service (Vendor) ---------  products
* Get Product
* Add Product
* Delete Product
* Update Product
2. Admin Service ----------- admins, messages, comments
* Admin auth
* Delete comment
* Ban customer, vendor

3. Account Service   ----------- customers, vendors
* Login
* Signup
* Google Login
* Admin Login / Vendor Login
* Forgot my password
* Customer Info Update 
4. Product Service (Customer) ----------- products, carts, wishlists
* Add to cart
* Add to wishlist 
* Delete item from cart
* Get product
* Get products?category
* Get products?keyword
* Create a list

5. Interaction Service ---- comments, products, messages, logs
* Comment
* Rate
* Complaint
* Impression
6. Checkout Service --- carts, orders, 
* Get product Info at card page
* Payment Info
* Cargo (We had only one cargo company in theory. We may not add this column)
* Order status
* Cancel order
