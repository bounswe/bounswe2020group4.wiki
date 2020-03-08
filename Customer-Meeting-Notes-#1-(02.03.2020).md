### Time&Location
   * 02 March 2020 (13.00-14.00)
   * BM 41

   ***

### Participants
* Koray Cetin
* Berke Ozdemir
* Berkay Alkan
* Meric Turan
* Suzan Uskudarli

   ***

### Agenda
1.  Asking the questions of the team, to the customer.

   ***

### Questions and Answers
1. What is wrong with hybrid applications? Flutter and Vue Native are libraries that converts Dart and JavaScript code into native code respectively. 
They are helpful and help developers to save their effort. Can they be used? The final product is no different than Java or Kotlin coded Android application.

   * It's not allowed, as mentioned in the description. Because, you trust a hybrid product and use it but it may let you down. It may not support all the features you think of, thus native code is better. Number of people in team is enough for it anyway.

2. What kind of information the users should provide when they are registering? What about the online sellers, do they still need to show their location? 
What kind of information do we require from each type of user upon sign-up?

   * Name, surname. e-mail and password from customers and vendors.
   * Birthday may be retrieved from customers for recommendations. But it must be retrieved after login, from profile page for example.
   * Customer-vendor messages may needed if a legal action is required. Users must approve this term at login.
   * Also at least one location from vendors.
   * Underage people are not allowed to use the product, so a checkbox can be implemented in signup.

3. What are the exact privileges of admins?
What are the purposes of admin? Do they function like "help center"?

   * Removing malignant/hostile/disturbing comments.
   * Intervening in a customer-vendor conflict, after a complaint.
   * Banning any user.
   * Can read messages after a legal action is made. e.g. Vendor didn't take a shoe back claiming that it's been used.

4. What kind of information can we get by looking user's interaction inside the website? 
(for the recommendation system, for example) How detailed are we allowed to collect the data?
Which one should we prefer when recommending a similar product to the user, the ones that is the same product from different vendors,
or similar(but not the same) products from any vendor?

   * We can collect any interaction user made in website. e.g. Products that user abandoned without buying, time spent on a page, search history...
   * Recommendations that increases the revenue is so important. Behaviors of the customer must be specified and used.
   * It doesn't make sense to recommend a product to a user after a purchase.
   * In registration, user must approve that his/her interactions in the site may be used for him/her to provide a better user experience.

5. Do we able to change the requirements as the project goes on?
   * It's nice not to change the requirements, but it's nearly impossible not to change them. Customer might forget to say something, developers might forget to ask some questions or customer might change her/his mind etc.

6. How do we notify our users? ( through the app, push notification, email etc)
   * Push notification is a must. User must be informed after a purchase via e-mail. If the user choose to be informed by e-mail after a discount of a product, then she/he can be informed by e-mail.

7. Is it possible for customers to perform combinations of search, filter and sort operations? (i.e filter by criteria A and B, then sort by Y)
   * Products must be filtered by product type (hat etc.) and a user must be able to sort this products by prices. It's nice to provide extra filters to the customer like color etc. If extra filter feature is going to be written in requirements, it must be defined with should.

8. Does the customer have anything in mind for the UI? (i.e How do we decide how the project will look?)
   * Design is not so important in this course. It's enough to have a fine and useful design. Templates are better but it's hard to getting used to them. Implementing our own design is easier and allowed. After making a design, customer can comment on it.

9. Do customers, vendor, admins and guest users each have different interfaces?
   * Yes.

10. Can a customer buy different products with only one purchase? / Can a customer buy products from different vendors with only one purchase? ( do we have a cart system? do we also have a cart page for our customers?)
    * Multiple products from different vendors can be added to cart, and the total fee can be paid at once. Cart page and after payment page(my orders) must be implemented. Also a wishlist should be implemented. User can create a list of products and buy them multiple times.

11. Are we going to have an active payment system working with real money or are we going to simulate payments somehow? How secure does it have to be?
    * There won't be a real payment system, it will only be simulated. 'KVKK' agreement must be approved at both of login and payment. Credit card numbers must be trivial like 123412341234. Expire date will shown as 01/25 etc. After pressing the purchase button, we may assume that payment process is done.

12. There are tasks that done individually and needs review, what do you suggest for reviewing? Should we do reviews to the tasks? 
Should we assign them to a specific person for each task?
    * Reviews must be done by different people. A person who does one task can review another one. Reviews should be assigned in the meetings too. And separate issues may created for reviews.

13. In which ways a customer can buy a product? Is cash on delivery supported?
    * Cash on delivery is a troublesome process, it's not necessary.

14. Will the vendors apply campaigns or discounts sometimes?
    * Yes, such features must be implemented for vendors.

15. Can vendors buy products like a customer, using the ss? (i.e filter by criteria A and B, then sort by Y)?
    * Vendor can't make a purchase. He/she can create another customer account with the same e-mail. Among vendors, e-mails are unique. Two different login type must be implemented for customers and vendors.

16. Are we going to have a complete product at the end of the course? ( i.e complete with a working backend, web and mobile front-ends)?
    * No, this type of project will be implemented in CMPE451 course.

17. How are we going to simulate an order leaving the vendor and arriving to a customer?
    * We'll be assume that process is being done. We'll only handle the money and the information. Customer can cancel the purchase before the vendor ship it. After the vendor make a shipment, customer will get a code for tracing his/her product. After that, customer can only return the product, can't cancel the order.

18. Is the communication between different user types specified in the requirements ( admin-vendor, user-vendor) in real time or delayed?
    * Communication will be in real-time.

19. Can all types of users access the platform from any of our software products? (i.e Can an admin log on from the mobile app?)
    * Yes they can.

### Other discussions
   1. In the requirement 1.1.3.4 'shall be a plus' must changed with 'should'. It's important to be careful about this issues.

   2. Sign-up part in the requirements is ambiguous, must be defined more specifically.

   3. Admin is a different type of user.

   4. We must inspire from 'KVKK's, but we can't copy and use them.

   5. Being aligned with the customer in the requirements is crucial. After being completely aligned, development is easier.

   6. After the user makes a purchase, we can hold the money for 3 days. When user approves that he/she got the product, money must be transferred to the vendor. If cargo is not arrived, customer can increase this 3 days interval.

***

### Action Items

|Task No.|Person|Task|Deadline|Completion time|    
|--------------|-----------|-----------|-------------------------|-------------------------|
|1|Berke Özdemir|Taking an action if required by examining the questions: 2, 3, 4, 6|08.03.2020 Sunday @23.59|Not completed yet|
|2|Katariina Korolainen|Taking an action if required by examining the questions: 7, 9, 10|08.03.2020 Sunday @23.59|Not completed yet|
|3|Eylül Yalçınkaya|Taking an action if required by examining the questions: 11, 14, 15|08.03.2020 Sunday @23.59|Not completed yet|
|4|Berkay Alkan|Taking an action if required by examining the questions: 17, 18(non-functional requirement), 19|08.03.2020 Sunday @23.59|08.03.2020 Sunday @19.58|
|5|Emre Girgin|Taking an action if required by examining the discussions: 1, 2, 6|08.03.2020 Sunday @23.59|08.03.2020 Sunday @13.40|