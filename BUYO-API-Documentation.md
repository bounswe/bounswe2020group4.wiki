# Base URL: http://localhost:8080/

# Base URL on Amazon server: http://3.138.113.101:8080/

## What is this app

This is backend of a e-commerce product which serves web and android applications.

## How to run the app

Once you are inside the backend/product_service folder, install docker and run

`docker-compose build`
`docker-compose up`

Web app is available on the base URL, you can query the app with any request tool.

## Endpoints

All of the endpoints returns responses in JSON format.

### Delete Comment

Deletes a comment from a product.

**Endpoint:** `/comment` \
**Method:** `DELETE` \
**Authorization:** None \
**Parameters:** id=5fcf71186e8db70012a8e2f3

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

### Add Comment

Adds a comment to a product.

**Endpoint:** `/comment` \
**Method:** `POST` \
**Authorization:** None \
**Parameters:** userId=123&productId=123&comment=asdadsdsadas

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": {"commentId": 324}}`

### Sort products

Sorts products according to rating, name and price in ascending or descending order.
sortingFactor parameter can be rating, name and price. sortingType can be ascending or descending.

**Endpoint:** `/products` \
**Method:** `POST` \
**Authorization:** None \
**Parameters:** categories=["Kids"]&sortingFactor=rating&subcategory=T-shirt&size=XS&brand=Adidas&color=Blue&sortingType=descending

**Response:** `{ status: { code: 200, message: "OK", }, data: { products: []}}`



### Get Categories

Returns an inspirational quote from a famous, historical person.

**Endpoint:** `/categories` \
**Method:** `GET` \
**Authorization:** None \
**Parameters:** None

**Response:** `{ status: { success: true, code: 200 }, data: { categories: [{ name: "Woman", path: "Woman", subcategories: [{ name: "Shoes", path: "Woman,Shoes", subcategories: []}] } ]}}`

### Get Products of a Category

Gets the products of a category

**Endpoint:** `/products` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** categories=["Kiz Cocuk", "Cocuk", "Kazak"]

**Response:** `{ status: { code: 200, message: "OK", }, data: { products: [ { category: ["Cocuk", "Kiz Cocuk", "Kazak"], sizes: null, colors: ["Red", "Blue", "White", "Purple", "Orange", "Black", "Grey", "Green"], name: "Kiz Cocuk Kalin Triko Kazak", id: 10002, imageUrl: "https://img-lcwaikiki.mncdn.com/mnresize/230/-/productimages/20192/4/3870373/l_20192-9wp531z4-gzn_a.jpg", rating: 4.92, price: 19.99, originalPrice: 39.99, brand: "Nike", stockValue: { Red: 82, Blue: 37, White: 35, Purple: 15, Orange: 53, Black: 26, Grey: 49, Green: 17, }, vendor: { name: "Ahmet", rating: 3.22, }, }, { category: ["Cocuk", "Kiz Cocuk", "Kazak"], sizes: null, colors: ["Red"], name: "Kiz Cocuk Kalin Triko Kazak", id: 10102, imageUrl: "https://img-lcwaikiki.mncdn.com/mnresize/230/-/productimages/20192/4/3870373/l_20192-9wp531z4-gzn_a.jpg", rating: 0.83, price: 19.99, originalPrice: 39.99, brand: "Jack & Jones", stockValue: { Red: 95, }, vendor: { name: "AyseTeyze", rating: 3.21, }, }, ], }, };`

### Get Products with Keyword

Returns the products whose title is the keyword.

**Endpoint:** `/products` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** keyword=cocuk

**Response:** `{ status: { code: 200, message: "OK", }, data: { products: [ { category: ["Cocuk", "Erkek Cocuk", "Ic Giyim"], sizes: null, colors: ["Red", "Blue", "White", "Purple", "Orange", "Black"], name: "Erkek Cocuk Pamuklu Atlet 2'li", id: 10001, imageUrl: "https://img-lcwaikiki.mncdn.com/mnresize/230/-/pim/productimages/20201/4041406/l_20201-0w1007z4-jyx_a.jpg", rating: 0.78, price: 22.99, originalPrice: 22.99, brand: "Adidas", stockValue: { Red: 17, Blue: 69, White: 72, Purple: 57, Orange: 71, Black: 44, }, vendor: { name: "Ahmet", rating: 3.22, }, }, { category: ["Cocuk", "Kiz Cocuk", "Kazak"], sizes: null, colors: ["Red", "Blue", "White", "Purple", "Orange", "Black", "Grey", "Green"], name: "Kiz Cocuk Kalin Triko Kazak", id: 10002, imageUrl: "https://img-lcwaikiki.mncdn.com/mnresize/230/-/productimages/20192/4/3870373/l_20192-9wp531z4-gzn_a.jpg", rating: 4.92, price: 19.99, originalPrice: 39.99, brand: "Nike", stockValue: { Red: 82, Blue: 37, White: 35, Purple: 15, Orange: 53, Black: 26, Grey: 49, Green: 17, }, vendor: { name: "Ahmet", rating: 3.22, }, }, ], }, }; `

### Get Product Detail

Returns the detailed information of a product.

**Endpoint:** `/products` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** id=10003

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": { "result": { "category": [ "Bebek", "Erkek Bebek", "Tulum" ], "sizes": null, "colors": [], "name": "Erkek Bebek Baskili Uyku Tulumu", "id": 10003, "imageUrl": "https://img-lcwaikiki.mncdn.com/mnresize/230/-/pim/productimages/20202/4457947/l_20202-0wg929z1-lsf_a.jpg", "rating": 0.53, "price": 89.99, "originalPrice": 89.99, "brand": "Watsons", "vendor": { "name": "Ahmet", "rating": 3.22 } } } }`

### Like / Dislike

Triggers the like or dislike event from a user to a product.

**Endpoint:** `/like` \
**Method:** `POST` \
**Authorization:** None \
**Parameters(Query):** customerId=12341&productId=10003

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

### Get Wishlist

Gets the wishlist of a user.

**Endpoint:** `/wishlist` \
**Method:** `GET` \
**Authorization:** None \
**Parameters:** customerId=12341

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": { "products": [ { "category": [ "Cilt", "Yüz Bakımı", "Yüz Maskesi" ], "sizes": null, "colors": null, "name": "Saf Kil Detoks Maskesi 50 ml", "id": 12312, "imageUrl": "https://img-watsons.mncdn.com/Content/Images/Thumbs/0320616_saf-kil-detoks-maskesi-50-ml.png", "rating": 1.2, "price": 69.95, "originalPrice": 69.95, "brand": "Nike", "stockValue": { "self": 45 }, "vendor": { "name": "AyseTeyze", "rating": 3.21 } } ] } }`

### Get Customer User Information

Gets a customer user's information.

**Endpoint:** `/account` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** id=1024&userType=customer

**Response:** `{"status": {"code": 200,  "message": "OK"},  "data": {"result": {"address": [],"email": "customer@mail.com", "id": 1024,  "password" = "1234", "gender" = "male"}}}`

### Get Vendor User Information

Gets a vendor user's information.

**Endpoint:** `/account` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** id=1024&userType=vendor

**Response:** `{"status": {"code": 200,  "message": "OK"},  "data": {"result": {"longitude": "long", "longitude": "lang", "email": "customer@mail.com", "id": 1024,  "password" = "1234", "company" = "vendor's company", "website" = "www.vendor.com",}}}`

### Login

Performs the login event of a user.

**Endpoint:** `/login` \
**Method:** `POST` \
**Authorization:** None \
**Parameters(Query):** userType=customer&email=mark@zucker.org&password=1234

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": { "userId": 10 } }`

### Vendor Sign-up

Performs the sign-up event for a vendor user.

**Endpoint:** `/signup` \
**Method:** `POST` \
**Authorization:** API key from .env file \
**Parameters(Query):**userType=vendor&email=mark@zucker.org&password=1234&longitude=long&latitude=lang&website=website.com&company=company

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": { "userId": 10 } }`

### Customer Sign-up

Performs the sign-up event for a customer user.

**Endpoint:** `/signup` \
**Method:** `POST` \
**Authorization:** API key from .env file \
**Parameters(Query):** userType=customer&email=mark@zucker.org&password=1234

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": { "userId": 10 } }`

### Reset the Mock Database

This endpoint is created for internal purposes, it can be used when the database is needed to initialized or reset.

**Endpoint:** `/db/`init \
**Method:** `POST` \
**Authorization:** API key from .env file \
**Parameters:** None

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

> ## Product Info
> 
> ProductInfo is an object where the attributes of a product and the quantity of it is defined. Its schema is 
> as follows:
>
>  > '{"attributes": [Attribute], "quantity": Number}'
> 
> where **Attribute's** schema is:
>
>  > '{"name": <ATT_NAME>, "value": <ATT_VALUE>}
>
> **ATT_NAME:** Name of the attribute the product have. E.g. _size, color, material, diskSizem, ..._
> **ATT_VALUE:** The value for the attribute specified. E.g. _red, Large, L, wood, 256GB, ..._
>
> Below endpoints use the above structure for productInfo objects.

### Add Product to Cart

Add a product to customer's cart. Product Info can be created as below:

PRODUCT_INFO = 
`{"attributes": [{"name": "size","value": "L"},{"name": "color","value": "Blue"}], "quantity": 1}`


**Endpoint:** `/cart` \
**Method:** `POST` \
**Authorization:** None \
**Parameters(Query):** customerId=1234567890abc&productId=0987654321abc&productInfo=<PRODUCT_INFO>

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

### Remove Product from Cart

Remove a product from customer's cart. Same endpoint as above is used, except the "quantity" field in ProductInfo should be missing when deletion is made. created as below:

PRODUCT_INFO = 
`{"attributes": [{"name": "size","value": "L"},{"name": "color","value": "Blue"}]}`

**Endpoint:** `/cart` \
**Method:** `DELETE` \
**Authorization:** None \
**Parameters(Query):** customerId=1234567890abc&productId=0987654321abc&productInfo=<PRODUCT_INFO>

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

### Get Products in the Customer Cart

Gets all products in a customer's cart. Product Info should be created as below:

**Endpoint:** `/cart` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** customerId=1234567890abc

**Response:** `{ "status": { "code": 200, "message": "OK"}, data: { products } }`

### Checkout Order

Create an order from the products in the cart.

**Endpoint:** `/order` \
**Method:** `POST` \
**Authorization:** None \
**Parameters(Query):** customerId=1234567890abc&creditCard={"name": "712837123","number": 1234666666667777,"expirationMonth": 10,"expirationYear": 2024,"cvc": 999}&address=ADDLATER

**Response:** `{ "status": { "code": 200, "message": "OK" }, data: {
          cartId: 7821478372,
          orderedProducts: orderedProducts,
          unavailableProducts: unavailableProducts,
          customerId: params.customerId,
        } }`

## Get Orders

Get the orders of a vendor, or customer.

**Endpoint:** `/order` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** id=721837123&userType=customer

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": { orders } }`

## Update Order Status

Update the status of the given order.

**Endpoint:** `/order` \
**Method:** `PATCH` \
**Authorization:** None \
**Parameters(Query):** userType=customer&userId=721837123&status=Approved&orderId=6as7dasdh

**Response:** `{ "status": { "code": 200, "message": "OK" } }`
