* Searching products
  - should utilize all information available in product pages & vendor profiles
  - includes semantic search (search for similar products)

* Filtering products by:
  - average customer review
  - brand
  - vendor
  - price range
  - (other?)

* Sorting products by:
  - popularity (bestsellers)
  - time of release (new arrivals)
  - price
  - customer review
  - number of comments
  - rating
  - (other?)

* Commenting on products
* Rating products
* Discovering categories
* Direct messaging with vendors

* Customers should be able to create private lists that they can
  - name
  - edit
  - delete
  - add products to, e.g. to keep track of changes in their price

* Customers need to have an _orders page_ to follow their orders
  - products can be either active (not yet delivered) or completed (delivered)
  - for both types there should be at least order date, product price, cargo information and delivery date
  - options for canceling active orders or returning completed ones
  - for each case (active, cancelled, completed, returned), the total amount of money spent should be available

* Vendors should be able to follow all their order processes as customers (see the list above). In addition, vendors should also be able to
  - communicate with platform admins about a certain product/order
  - cancel an order (e.g. if out of stock) during _order processing stage_ 

* Same product can be sold by different vendors, in this case product data should be distinguished
* Users sign up providing data according to their user type(vendor or customer)
* Using google account for signing up/in is a plus
* Vendors specify their store location through Google Maps
* During registration, email address should be verified
* Guests can search for products, view the prices and read user comments about products
* 4 types of users: vendor, customer, guest and admin

* Notifications for both customers & vendors
  - e.g. a customer can choose to be notified if product prices change (at all), or when the price of a chosen product goes below their price limit

* A recommendation system. The platform should recommend certain products to the users based on their interactions on the platform.

* Support [W3C Activity Streams protocol](https://www.w3.org/TR/activitystreams-core/) so that the activities on the platform are expressed as a stream.
 - including the actions taken by vendors e.g. adding a new product, discounts

* A web application and a native Android application. The mobile app should not be a PWA or hybrid application like Angular & Ionic combination or Cordova.

* Deployable to a configurable server, Amazon EC2 or Digital Ocean.

* [Dockerized](https://en.wikipedia.org/wiki/Docker_(software))

* Follow [W3C standards](https://www.w3.org/standards/) and the the standards of the used packages.

* Follow rules defined by [GPDR](https://gdpr-info.eu) and [KVKK](https://kvkk.gov.tr). The personal information, contact information, copyrighted contents, license issues and everything related to these paradigms should be respected and considered.

* Open-source software with appropriate use permissions may be used, as long as it is properly attributed and documented, and unless otherwise specified.


_Eylül Yalçınkaya_

_Katariina Korolainen_

_Salih Kasım Benli_

