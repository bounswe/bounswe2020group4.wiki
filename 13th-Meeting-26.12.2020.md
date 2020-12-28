## Time & Location
* December 26th 2020, 13:00
* Zoom

## Attendees
- [x] Alperen Bağ
- [x] Berkay Alkan
- [ ] Berke Can Gürer
- [x] Burak Çuhadar
- [x] Çağrı Çiftçi
- [x] Emre Girgin
- [x] Eylül Yalçınkaya
- [x] Koray Çetin
- [x] Mehmet Erdinç Oğuz
- [x] Meriç Üngör
- [x] Muhammed Olcayto Türker
- [x] Veli Can Ünal

## Agenda
- Alignment between backend, frontend and android.
- Creating customer meeting scenarios.

- Address to documentation 
- Update profile to documentation
- Update get profile doc
- name surname tek field halinde donulucek vendor customerda 2 field gelicek
- phone number update profile
- Credit card verification
- Orderda delivered tarihi gosterilebilir
- Rate commente eklenebilir

## Discussion
- Backend team should update the documentation for some endpoints.
- Some endpoints need small changes.
- Functionalities that ready to present are discussed.
- Customer meeting scenarios are prepared.

## Available Features
- Cart
- Checkout
- Search
- Product List
- Vendor sign in/sign up
- Filter/sort
- Profile information/change password
- Addresses
- orders
- Add Comment / Rate

## Presentation
### Scenario(WEB): Battal Dede and his grandson
- Start as logged in
- Search for a product
- Filter the products
- Look at the product details, read some comments and add a different size/color
- Click cart and checkout
- Redirect to profile info for name-surname
- Update profile information
- Click cart and checkout (False credit cart attempt)
- Look at the contract and feel lazy and close it
- Alert success
- Go to orders
- Look at the order and feel relieved
- Look at delivered
- Give low feedback
- Add a comment to the product

### Scenario(Android): Battal Dede's Daughter-in-law
- Start as logged in
- Go to the cart
- Realize there is an old product and delete it from cart
- Go back to one of the categories to add a product
- Sort the products
- Add a product
- Go back to cart
- Look at the addresses and add an additional address
- Go back to cart
- Checkout
- Go to orders
- Go to delivered
- Realize an order he/she didn't buy
- Call his wife and can't get through
- Decides to just change his password for now and goes to change password
- Passwords doesn't match for the first time
- Then success

## Action items
- Address and profile endpoints should be added to documentation.
- Name and surname will be sent to backend as separate fields.
- Phone number should be added to update profile.
- Rating should be added while commenting a product.
- Rating is mandatory, commenting is optional while giving a feedback
