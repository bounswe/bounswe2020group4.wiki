* Searching products **(Functional - System - Search - Searching Mechanism)** 
  - should utilize all information available in product pages & vendor profiles
  - includes semantic search (search for similar products)

* Filtering products by: **(Functional - System - Searching - Filtering Mechanism)** 
  - average customer review
  - brand
  - vendor
  - price range
  - Product specified features (size, color, technical features, ...)
  - (other?)

* Sorting products by: **(Functional - System - Searching - Sorting Mechanism )** 
  - popularity (bestsellers)
  - time of release (new arrivals)
  - price
  - customer review
  - number of comments
  - rating
  - (other?)

* Commenting on products  **(Functional - System - Interactions )** 
* Rating products **(Functional - System - Interactions )** 
* Discovering categories **(Functional - System - Interface )** 
* Direct messaging with vendors **(Functional - System - Interactions)** **(Functional - User - Social Interactions)**   

* Customers should be able to create private lists that they can **(Functional - System - Product)**
  - name
  - edit
  - delete
  - add products to, e.g. to keep track of changes in their price
* Customers may create their own wishlist. **(Functional - User - User Types - Customer)**

* Customers need to have an _orders page_ to follow their orders **(Functional - System - Order Process)**
  - products can be either active (not yet delivered) or completed (delivered)
  - for both types, there should be at least order date, product price, cargo information, and delivery date
  - options for canceling active orders or returning completed ones
  - for each case (active, canceled, completed, returned), the total amount of money spent should be available
* Customers can keep track of their orders. **(Functional - User - User Type - Customer)**

* Vendors should be able to follow all their order processes as customers (see the list above). In addition, vendors should also be able to  **(Functional - System - Order Process)**
  - communicate with platform admins about a certain product/order
  - cancel an order (e.g. if out of stock) during _order processing stage_ 
* Vendors can keep track of their orders. **(Functional - User - User Type - Vendors)**
* Vendors can communicate with platform admins about a certain product/order **(Functional - User - Social Interactions)**

* The same product can be sold by different vendors, in this case, product data should be distinguished. **(Functional - System - Product)** 
* Users sign up providing data according to their user type(vendor or customer) **(Functional - User - Sign Up)** 
* E-mail addresses shall be unique. **(Functional - User - Sign up)**
* User passwords shall be in the specified form. **(Functional - User - Sign up)**
* Using google account for signing up/in is a plus **(Functional - User - Sign up/Sign in)**
* Vendors specify their store location through Google Maps **(Functional - User - User Types - Vendor)**
* During registration, the email address should be verified **(Functional - User - Sign up)**
* Guests can search for products, view the prices and read user comments about products **(Functional - System - Searching)** **(Functional - User - User Types - Guest User)**
* 4 types of users: vendor, customer, guest, and admin **(Functional - User - User Types)** *User types ın altında her user tipi için bir sub başlık olacak. Her user'ın unique özellikleri o sub başlıklarda belirtilecek.*

* Notifications for both customers & vendors
  - e.g. a customer can choose to be notified if product prices change (at all), or when the price of a chosen product goes below their price limit **(Functional - System Requirements - Notifications)**

* A recommendation system. The platform should recommend certain products to the users based on their interactions on the platform.  **(Functional - System Requirements - Recommendation)**

* Support [W3C Activity Streams protocol](https://www.w3.org/TR/activitystreams-core/) so that the activities on the platform are expressed as a stream **(Non-Functional - Annotations)**
  - including the actions taken by vendors e.g. adding a new product, discounts 

* A web application and a native Android application. The mobile app should not be a PWA or hybrid application like Angular & Ionic combination or Cordova.**(Non-Functional - Availability and Accessibility)**

* Deployable to a configurable server, Amazon EC2 or Digital Ocean. **(Non-Functional - Availability and Accessibility)**

* [Dockerized](https://en.wikipedia.org/wiki/Docker_(software)) **(Non-Functional - Availability and Accessibility)**

* Follow [W3C standards](https://www.w3.org/standards/) and the standards of the used packages. **(Non-Functional - Annotations)**

* Follow rules defined by [GPDR](https://gdpr-info.eu) and [KVKK](https://kvkk.gov.tr). The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms should be respected and considered. **(Non-Functional - Security and Privacy)**

* Open-source software with appropriate use permissions may be used, as long as it is properly attributed and documented, and unless otherwise specified. **(Non-Functional - Availability and Accessibility)**

* System interface language shall be English. **(Functional - System - Interface)**
* The system shall support Turkish characters. **(Functional - System - Interface)**

**Extracting** <br>
_Eylül Yalçınkaya_

_Katariina Korolainen_

_Salih Kasım Benli_

**Categorizing** <br>
_Çağrı Çiftçi_

_Olcayto Türker_

_Emre Girgin_