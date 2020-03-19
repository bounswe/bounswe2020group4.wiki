#  Glossary
* **Campaign:** Campaigns include discounts for buying in bulk (discount on a single product is not included) such as but not limited to: buying 3 items but paying for 2, discount of 10% for orders more than 100 TL, free shipment.  
* **Cart**: A functionality for customer users that enables them to save the products they want to buy. The customers can then order the products saved in the cart to buy them all at once.
* **Customer**: A logged-in user with the special privileges of creating wish-lists, ordering products and tracking orders.
* **Guest user:** A non-logged in user with the ability to search, display and read comments on products.
* **Notification:** Message sent by the platform to notify users of an event. (i.e. item price changes, direct messages, etc.)
* **Order processing stage:** Time-frame between a customer ordering product and them receiving it.
* **Orders Page:** A special page for customers and vendors. Customers can track their orders and interact with their orders on this page(i.e cancel an order, message a vendor, etc.). Vendors can also track the orders made for their products and cancel the orders in case of a problem(such as stock issues). 
* **Platform:** The software product as a whole.
* **Product:** Each of the items that are available for sale via the platform.
* **User:** People that interact with the platform.
* **Vendor:** Class of users that are offering products in exchange for money.
* **Wish-list:** An interface customers to keep track of the products they are interested in.


# Requirements
## 1. Functional Requirements
<details>
<summary><strong> 1.1 User Requirements </strong></summary> 

* **1.1.1 User Types**

    * **1.1.1.1 Customer**
        * **1.1.1.1.1** Customers shall be able to search for products.
        * **1.1.1.1.2** Customers shall be able to filter searched products based on average customer review, brand, vendor, and price range.
        * **1.1.1.1.3** Customers shall be able to sort searched products based on best-selling, latest arrival time,  price, average customer review, number of comments, and rating.
        * **1.1.1.1.4** Customers shall be able to create **Wishlists**.
	        * **1.1.1.1.4.1** Customers shall be able to save a wishlist, to purchase the same list of items multiple times.
        * **1.1.1.1.5** Customers shall have a **Cart** page.  
	        * **1.1.1.1.5.1** Customers shall be able to add products to their Cart.
	        * **1.1.1.1.5.2** Customers shall be able to purchase all items from their Cart at once.
        * **1.1.1.1.6** Customers shall have an **Orders page**.  
	        * **1.1.1.1.6.1** Customers shall be able to see all their purchased items in the Orders page.
	        * **1.1.1.1.6.2** Customers shall be able to cancel their active orders in the Orders page before they have been shipped.
	        * **1.1.1.1.6.3** After the items have been delivered, customers shall be able to return the delivered orders in the Orders page.
	        * **1.1.1.1.6.4** Customers shall be able to see total amount of money they have spent so far in the Orders page. The total differs based on the actions the customer has taken, such as returning an item or cancelling an order.
        * **1.1.1.1.7** Customers shall be able to receive notifications.
	        * **1.1.1.1.7.1** Customers shall be notified when an order is delivered.
	        * **1.1.1.1.7.2** Customers shall be able to choose to be notified if the price of a chosen product changes.
	        * **1.1.1.1.7.3** Customers shall be able to choose to be notified if a product that is out of stock is available again.
        * **1.1.1.1.8** Customers shall be able to comment on the products that they have bought, after the products have been delivered.
        * **1.1.1.1.9** Customers shall be able to rate the products that they have bought, after the products have been delivered.
        * **1.1.1.1.10** Customers shall be able to access the platform from any software device.

    * **1.1.1.2 Vendor**
        * **1.1.1.2.1** Vendors shall be able to keep track of their orders via the orders page.
        * **1.1.1.2.2** Vendors shall specify at least one store location through Google Maps.
        * **1.1.1.2.3** Vendors shall be able to cancel an order which is in the order processing stage.
        * **1.1.1.2.4** Vendors shall be notified if an order is canceled.
        * **1.1.1.2.5** Vendors shall be able to access the platform from any software device.
        * **1.1.1.2.6** Vendors shall be able to make a discount on a product for a certain time span.
        * **1.1.1.2.7** Vendors shall be able to create campaigns for certain products for a certain time span.
        * **1.1.1.2.8** Vendors shall not be able to make purchases using their vendor account.

    * **1.1.1.3 Guest User**
        * **1.1.1.3.1** Guests shall be able to search for products.
        * **1.1.1.3.2** Guests shall be able to view the prices.
        * **1.1.1.3.3** Guests shall be able to read user comments about products.
        * **1.1.1.3.4** Guests shall be able to access the platform from any software device.
        * **1.1.1.3.5** Guests shall be required to sign up during their purchase process.

    * **1.1.1.4 Admin**
        * **1.1.1.4.1** Admins shall be able to ban customers or vendors.
        * **1.1.1.4.2** Admins shall be able to access the platform from any software device.

* **1.1.2 Social Interactions**
    * **1.1.2.1** Customer users shall message with vendors directly. 
    * **1.1.2.2** Vendors shall be able to communicate with platform admins about a certain product/order.

* **1.1.3 Sign up**
    * **1.1.3.1** Customer and vendor users shall provide an e-mail and a password while they are signing up. Besides, vendors shall provide their location during registration.
    * **1.1.3.2** E-mail address and user type pairs should be unique. (i.e. there can be a customer and a vendor accounts using the same e-mail.
    * **1.1.3.3** User passwords should be in the form of alphanumeric and at least 6 characters long.
    * **1.1.3.4** Google account should be used for signing up/in.
    * **1.1.3.5** During registration, the email address should be verified.
    * **1.1.3.6** All user types must accept a KVKK agreement to signup.

</details>
<details>
<summary><strong> 1.2 System Requirements </strong></summary> 

* **1.2.1 Search**
    * **1.2.1.1 Searching Mechanism**
        * **1.2.1.1.1** Searching products shall utilize all information available in product pages & vendor profiles, such as names, features and ratings.
        * **1.2.1.1.2** Searching Mechanism shall include semantic search (search for similar products).
        * **1.2.1.1.3** Searching Mechanism shall include combinative search.
            * **1.2.1.1.3.1** Searching Mechanism shall enable searching for an item and sorting the results by price.
            * **1.2.1.1.3.2** Searching Mechanism should enable searching for an item and sorting the results by other features, such as color.
    * **1.2.1.2 Filtering Mechanism**
        * **1.2.1.2.1** Products shall be filtered by average customer review.
        * **1.2.1.2.2** Products shall be filtered by brand.
        * **1.2.1.2.3** Products shall be filtered by vendor.
        * **1.2.1.2.4** Products shall be filtered by price range.
        * **1.2.1.2.5** Products shall be filtered by product specified features(size, color, technical features, ...).
    * **1.2.1.3 Sorting Mechanism**
        * **1.2.1.3.1** System shall sort products by popularity (bestsellers).
        * **1.2.1.3.2** System shall sort products by the time of release (new arrivals). 
        * **1.2.1.3.3** System shall sort products by price.
        * **1.2.1.3.4** System shall sort products by customer review.
        * **1.2.1.3.5** System shall sort products by number of comments.
        * **1.2.1.3.6** System shall sort products by rating.

* **1.2.2 Interactions**
    * **1.2.2.1** Customer users shall be able to comment on products.  
    * **1.2.2.2** Customer users shall be able to rate products.
    * **1.2.2.3** Customers and admins shall message with vendors directly.

* **1.2.3 Interface**
    * **1.2.3.1** System shall have categories for discovering new products.
    * **1.2.3.2** All user types (Guest, Customer, Vendor, Admin) shall have different interfaces.

* **1.2.4 Product**
    * **1.2.4.1** Customers shall be able to create private lists that they can name, edit, delete, add products to, e.g. to keep track of the items' prices.
    * **1.2.4.2** When the same product is sold by different vendors, product data shall be distinguished.

* **1.2.5 Order Process** 
    * **1.2.5.1 Customer's Orders Page**
        * **1.2.5.1.1** Orders shall be seen as either active (not yet delivered) or completed (delivered).
        * **1.2.5.1.2** For both active or completed cases, there shall be product information, order date, product price, cargo information, and delivery date.
        * **1.2.5.1.3** There shall be options for canceling active orders or returning completed ones.
        * **1.2.5.1.4** For each case (active, canceled, completed, returned), the total amount of money spent shall be available.

    * **1.2.5.2 Vendor's Orders Page**
        * **1.2.5.2.0** Vendors shall be able to confirm an order.
        * **1.2.5.2.1** Orders shall be seen as either active (not yet delivered) or completed (delivered).
        * **1.2.5.2.2** For both active or completed cases, there shall be product information, order date, product price, cargo information, and delivery date.  
        * **1.2.5.2.3** Vendors shall be able to communicate with platform admins about a certain product/order.
        * **1.2.5.2.4** Vendors shall be able to cancel an order (e.g. if out of stock) during order processing stage.
        * **1.2.5.2.5** Vendors shall be able to see all orders and the total earnings.
        * **1.2.5.2.6** Vendors shall be able to disable and re-enable new orders for a product (e.g. if out of stock).

* **1.2.6 Notifications**
    * **1.2.6.1** Customers shall be able to choose notified if the price of a chosen product changes.
    * **1.2.6.2** Customers shall be able to choose notified if a product that is out of stock is available again.
    * **1.2.6.3** Customers shall be notified when the order is delivered.
    * **1.2.6.4** Vendors shall be notified if an order is canceled.

* **1.2.7 Recommendation**
    * **1.2.7.1** The platform shall recommend certain products to the users based on their interactions on the platform.  

* **1.2.8 Payment**
    * **1.2.8.1** When a customer makes a purchase, the platform keeps the money for three days. When the user approves that he/she got the product, money must be transferred to the vendor.
    * **1.2.8.2** If the cargo has not arrived to the customer yet, the customer can extend the period for approval of the product.
    * **1.2.8.3** Customer must approve an e-commerce shopping agreement to be able to make the payment.




</details>



## 2. Nonfunctional Requirements
<details>
<summary><strong> 2.1 Availability </strong></summary>

* **2.1.1** There shall be a web application and native Android/iOS applications. 
* **2.1.2** The mobile app should not be a PWA or hybrid application like Angular & Ionic combination or Cordova.
* **2.1.3** Platform shall be deployable to a configurable server, Amazon EC2 or Digital Ocean.
* **2.1.4** Platform shall be [Dockerized](https://en.wikipedia.org/wiki/Docker_(software)).
* **2.1.5** Open-source software with appropriate use permissions shall be used, as long as it is properly attributed and documented, and unless otherwise specified.
* **2.1.6** System shall support Turkish characters. 
* **2.1.7** Communication between different user types shall be in real time.

</details>

<details>
<summary><strong> 2.2 Standards </strong></summary>

* **2.2.1** System shall support [W3C Activity Streams protocol](https://www.w3.org/TR/activitystreams-core/) so that the activities on the platform are expressed as a stream - including the actions taken by vendors e.g. adding a new product, discounts. 
* **2.2.2** System shall follow [W3C standards](https://www.w3.org/standards/) and the standards of the used packages.

</details>

<details>
<summary><strong> 2.3 Privacy </strong></summary>

* **2.3.1** System shall follow rules defined by [GPDR](https://gdpr-info.eu) and [KVKK](https://kvkk.gov.tr). 
* **2.3.2** The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms should be respected and considered.

</details>

<details>
<summary><strong> 2.4 Security </strong></summary>

* **2.4.1** User passwords should be encrypted before stored in the database.
* **2.4.2** Users should be sent a verification mail when they want to change their passwords. Until the users click the link in the mail, their passwords should not be changed. 

</details>


**Extracting** <br>
_Eylül Yalçınkaya_

_Katariina Korolainen_

_Salih Kasım Benli_

**Categorizing** <br>
_Çağrı Çiftçi_

_Olcayto Türker_

_Emre Girgin_

**Writing categorized Requirements formally & Glossary** <br>
_Berkay Alkan_

_Berke Özdemir_

_Burak Çuhadar_

