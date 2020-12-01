## Time & Location
* December 1st 2020, 15:00
* Zoom

## Attendees
- [x] Alperen Bağ
- [x] Berkay Alkan
- [x] Berke Can Gürer
- [x] Burak Çuhadar
- [x] Çağrı Çiftçi
- [x] Emre Girgin
- [x] Eylül Yalçınkaya
- [ ] Koray Çetin
- [x] Mehmet Erdinç Oğuz
- [x] Meriç Üngör
- [x] Muhammed Olcayto Türker
- [x] Veli Can Ünal

## Agenda
1. Milestone 1 detailed feedback from customer
2. Project plan overall update

## Discussion
- Product object should include size and color information, we should pull the information when we ask for the product details so that we can show non-existent sizes, etc. accordingly
- Use google maps for vendor sign/in and sign/up and return lat, long to backend
- We should show the address of vendors to users
- Vendor signin don't have the ability to sign in with google
- No need to ask vendor for id number, tac number etc. We can ask the vendor for a domain and email with that domain.
- Users have to verify their emails before signing in (Except signing in with google).
- Project plan updates:
- - From Milestone 1:
- - - Improve product detail page
- - - - Product size (with stock info)
- - - - Product color (with stock info)
- - - - Product description
- - - - Product comments
- - - - - Add comment
- - - - - Get comments
- - - - - Remove comment (optional)
- - - (FRONTEND) Category products page
- - - Add product to wishlist/shopping cart from product list page
- - - Convert Dataset to English
- - - Create collections (sub-wishlist)
- - Already planned for Milestone 2:
- - - Extract new product data with size and color info
- - - - Clothing
- - - Sign-in/sign-up
- - - - KVKK ve Uzaktan Mesafeli bir sozlesme
- - - - Vendor sign-in/sign-up
- - - - - Long/lat
- - - - - Tax no, legal requirements
- - - Orders page
- - - - User can rate the product after the shipment is delivered
- - - - Two order status type
- - - - - Paid
- - - - - Delivered
- - - Payment flow
- - - - Cart
- - - - Checkout
- - - - - Get available addresses
- - - - - Add new address
- - - - - Add credit card info
- - - - KVKK ve Uzaktan Mesafeli bir sozlesme
- - - Profile page
- - - - Name
- - - - Surname
- - - - Email
- - - - Phone number
- - - - Address info
- - Milestone-3 and beyond(2nd customer meeting)
- - - Email verification(sign-up)
- - - - Forgot my password
- - - Google sign-in/sign-up
- - - Filter and sort
- - - Vendor
- - - - Add product
- - - - See their products

- CI/CD process
- - Dir hierarchy
- - - E-Commerce
- - - - Backend
- - - - Frontend
- - - - Android
- - Master branch
- - - All pushes to this branch will be automatically deployed to aws
- - Development branch



