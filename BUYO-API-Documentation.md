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

### Add Address to Customer User

Adds an address to a customer. Note: addressTitle must be unique.

**Endpoint:** `/account/address` \
**Method:** `POST` \
**Authorization:** None \
**Parameters:** id=123&address={"addressTitle": "home", "city": "istanbul", "province": "sarıyer", "street": "elm", "address": "dksdssd"}

**Response:** `{ "status": { "code": 200, "message": "OK" }}`

### Update Address of Customer User

Updates adress of a customer with given addressTitle.

**Endpoint:** `/account/address` \
**Method:** `PATCH` \
**Authorization:** None \
**Parameters:** id=123&address={"addressTitle": "home", "city": "denizli", "province": "merkez", "street": "elm", "address": "dksdssd"}

**Response:** `{ "status": { "code": 200, "message": "OK" }}`

### Delete Address of Customer User

Deletes address of a customer with given addressTitle.

**Endpoint:** `/account/address` \
**Method:** `DELETE` \
**Authorization:** None \
**Parameters:** id=123&address={"addressTitle": "home"}

**Response:** `{ "status": { "code": 200, "message": "OK" }}`

### Add Comment

Adds a comment to a product.

**Endpoint:** `/comment` \
**Method:** `POST` \
**Authorization:** None \
**Parameters:** userId=123&productId=123&comment=asdadsdsadas&rating=4.23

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
**Parameters(Query):**?categories=["Phones"]
**Warning:** "filterCriterias" shows that which attributes can we use the current category.
**Response:** 
```
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "products": {
            "productList": [
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 21
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 18
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S8",
                    "price": 2800,
                    "originalPrice": 3000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472046",
                    "rating": 4,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "JohnsShop",
                        "rating": 4.23,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e6"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 54
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 74
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S9",
                    "price": 4000,
                    "originalPrice": 4200,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472057",
                    "rating": 4.4,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "Ahmet",
                        "rating": 3.22,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e7"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "6 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 95
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "6 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 95
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S10",
                    "price": 4500,
                    "originalPrice": 5000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472078",
                    "rating": 4.4,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "AyseTeyze",
                        "rating": 3.21,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e8"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 47
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 94
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S7",
                    "price": 4500,
                    "originalPrice": 5000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472099",
                    "rating": 3.5,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "JohnsShop",
                        "rating": 4.23,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e9"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 39
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 23
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Iphone 8",
                    "price": 4700,
                    "originalPrice": 5000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721010",
                    "rating": 4.8,
                    "brand": "Apple",
                    "vendor": {
                        "name": "Pablos",
                        "rating": 2.43,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601ea"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 42
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 45
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Iphone 6",
                    "price": 5200,
                    "originalPrice": 5500,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721211",
                    "rating": 4,
                    "brand": "Apple",
                    "vendor": {
                        "name": "Pablos",
                        "rating": 2.43,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601eb"
                }
            ],
            "filterCriterias": [
                {
                    "name": "screenSize",
                    "displayName": "Screen Size",
                    "possibleValues": [
                        "5.5 Inch",
                        "6 Inch",
                        "5 Inch"
                    ]
                },
                {
                    "name": "RAM",
                    "displayName": "RAM",
                    "possibleValues": [
                        "4 GB",
                        "8 GB"
                    ]
                },
                {
                    "name": "diskSize",
                    "displayName": "Disk Size",
                    "possibleValues": [
                        "64 GB",
                        "128 GB"
                    ]
                }
            ]
        }
    }
}
```

### Get Products with Keyword

Returns the products whose title is the keyword.

**Endpoint:** `/products` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** search=cocuk

**Response:** `{ status: { code: 200, message: "OK", }, data: { products: [ { category: ["Cocuk", "Erkek Cocuk", "Ic Giyim"], sizes: null, colors: ["Red", "Blue", "White", "Purple", "Orange", "Black"], name: "Erkek Cocuk Pamuklu Atlet 2'li", id: 10001, imageUrl: "https://img-lcwaikiki.mncdn.com/mnresize/230/-/pim/productimages/20201/4041406/l_20201-0w1007z4-jyx_a.jpg", rating: 0.78, price: 22.99, originalPrice: 22.99, brand: "Adidas", stockValue: { Red: 17, Blue: 69, White: 72, Purple: 57, Orange: 71, Black: 44, }, vendor: { name: "Ahmet", rating: 3.22, id: "5823324823csdsadf237"}, }, { category: ["Cocuk", "Kiz Cocuk", "Kazak"], sizes: null, colors: ["Red", "Blue", "White", "Purple", "Orange", "Black", "Grey", "Green"], name: "Kiz Cocuk Kalin Triko Kazak", id: 10002, imageUrl: "https://img-lcwaikiki.mncdn.com/mnresize/230/-/productimages/20192/4/3870373/l_20192-9wp531z4-gzn_a.jpg", rating: 4.92, price: 19.99, originalPrice: 39.99, brand: "Nike", stockValue: { Red: 82, Blue: 37, White: 35, Purple: 15, Orange: 53, Black: 26, Grey: 49, Green: 17, }, vendor: { name: "Ahmet", rating: 3.22, id: "312873128jcds723e2" }, }, ], }, }; `

### Get Product Detail

Returns the detailed information of a product.

**Endpoint:** `/product` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** id=5fe86281a17abd0012d601eb

**Response:** 
```
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "result": {
            "category": [
                "Electronics",
                "Phones"
            ],
            "productInfos": [
                {
                    "attributes": [
                        {
                            "name": "screenSize",
                            "value": "5.5 Inch"
                        },
                        {
                            "name": "RAM",
                            "value": "4 GB"
                        },
                        {
                            "name": "diskSize",
                            "value": "64 GB"
                        }
                    ],
                    "stockValue": 21
                },
                {
                    "attributes": [
                        {
                            "name": "screenSize",
                            "value": "5.5 Inch"
                        },
                        {
                            "name": "RAM",
                            "value": "4 GB"
                        },
                        {
                            "name": "diskSize",
                            "value": "128 GB"
                        }
                    ],
                    "stockValue": 18
                }
            ],
            "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
            "name": "Samsung S8",
            "price": 2800,
            "originalPrice": 3000,
            "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472046",
            "rating": 4,
            "brand": "Samsung",
            "vendor": {
                "name": "Pablos",
                "rating": 2.43,
                "id": "11323123asjdac8a123"
            },
            "id": "5ff37169542dbb0012339131",
            "comments": [
                {
                    "id": "5fe8af602e7b430019d8004c",
                    "rating": 4.23,
                    "text": "niceee",
                    "owner": {
                        "username": "Koray Cetin",
                        "email": "koray@gmail.com",
                        "id": "3129281hasda91892312"
                    }
                }
            ],
            "filterCriterias": [
                {
                    "name": "screenSize",
                    "displayName": "Screen Size",
                    "possibleValues": [
                        "5.5 Inch"
                    ]
                },
                {
                    "name": "RAM",
                    "displayName": "RAM",
                    "possibleValues": [
                        "4 GB"
                    ]
                },
                {
                    "name": "diskSize",
                    "displayName": "Disk Size",
                    "possibleValues": [
                        "64 GB",
                        "128 GB"
                    ]
                }
            ]
        }
    }
}
```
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

**Response:** `{ "status": { "code": 200, "message": "OK" }, "data": { "products": [ { "category": [ "Cilt", "Yüz Bakımı", "Yüz Maskesi" ], "sizes": null, "colors": null, "name": "Saf Kil Detoks Maskesi 50 ml", "id": 12312, "imageUrl": "https://img-watsons.mncdn.com/Content/Images/Thumbs/0320616_saf-kil-detoks-maskesi-50-ml.png", "rating": 1.2, "price": 69.95, "originalPrice": 69.95, "brand": "Nike", "stockValue": { "self": 45 }, "vendor": { "name": "AyseTeyze", "rating": 3.21, "id": "3129281hasda91892312" } } ] } }`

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
**Method:** `POST` \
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

### Empty the Cart

Remove all products in a customer's cart.

**Endpoint:** `/cart` \
**Method:** `DELETE` \
**Authorization:** None \
**Parameters(Query):** customerId=1234567890abc

**Response:** `{ "status": { "code": 200, "message": "OK"} }`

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


## Filter Data

Update the status of the given order.

**Endpoint:** `/products` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** /products?brand=LC Waikiki&color=Green&categories=["Bag"]
**Warning:** "filterCriterias" shows that which attributes can we use the current category.
**Response:** 

```
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "products": {
            "productList": [
                {
                    "category": [
                        "Men Clothing",
                        "Bag",
                        "Backpack"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "size",
                                    "value": "20L"
                                },
                                {
                                    "name": "color",
                                    "value": "Green"
                                }
                            ],
                            "stockValue": 68
                        }
                    ],
                    "description": "Men casual 20L backpack. It's smart and very useful.",
                    "name": "Men Casual Grey Backpack",
                    "price": 89.99,
                    "originalPrice": 111.99,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146597058",
                    "rating": 3.97,
                    "brand": "LC Waikiki",
                    "vendor": {
                        "name": "Ahmet",
                        "rating": 3.22,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601bb"
                }
            ],
            "filterCriterias": [
                {
                    "name": "size",
                    "displayName": "Size",
                    "possibleValues": [
                        "70L",
                        "20L"
                    ]
                },
                {
                    "name": "color",
                    "displayName": "Color",
                    "possibleValues": [
                        "Green"
                    ]
                }
            ]
        }
    }
}
```

## Sort Data

Update the status of the given order.

**Endpoint:** `/products` \
**Method:** `GET` \
**Authorization:** None \
**Parameters(Query):** ?sortingFactor=name&sortingType=ascending&categories=["Phones"]
** :warning:  Warning:** 
"sortingType" can be "ascending" or "descending". 
"sortingFactor" can be "name", "rating","originalPrice" & "price"
**Response:** 
```
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "products": {
            "productList": [
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 42
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 45
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Iphone 6",
                    "price": 5200,
                    "originalPrice": 5500,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721211",
                    "rating": 4,
                    "brand": "Apple",
                    "vendor": {
                        "name": "Pablos",
                        "rating": 2.43,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601eb"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 39
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 23
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Iphone 8",
                    "price": 4700,
                    "originalPrice": 5000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721010",
                    "rating": 4.8,
                    "brand": "Apple",
                    "vendor": {
                        "name": "Pablos",
                        "rating": 2.43,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601ea"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "6 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 95
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "6 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 95
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S10",
                    "price": 4500,
                    "originalPrice": 5000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472078",
                    "rating": 4.4,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "AyseTeyze",
                        "rating": 3.21,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e8"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 47
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 94
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S7",
                    "price": 4500,
                    "originalPrice": 5000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472099",
                    "rating": 3.5,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "JohnsShop",
                        "rating": 4.23,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e9"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 21
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "4 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 18
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S8",
                    "price": 2800,
                    "originalPrice": 3000,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472046",
                    "rating": 4,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "JohnsShop",
                        "rating": 4.23,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e6"
                },
                {
                    "category": [
                        "Electronics",
                        "Phones"
                    ],
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "64 GB"
                                }
                            ],
                            "stockValue": 54
                        },
                        {
                            "attributes": [
                                {
                                    "name": "screenSize",
                                    "value": "5.5 Inch"
                                },
                                {
                                    "name": "RAM",
                                    "value": "8 GB"
                                },
                                {
                                    "name": "diskSize",
                                    "value": "128 GB"
                                }
                            ],
                            "stockValue": 74
                        }
                    ],
                    "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                    "name": "Samsung S9",
                    "price": 4000,
                    "originalPrice": 4200,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472057",
                    "rating": 4.4,
                    "brand": "Samsung",
                    "vendor": {
                        "name": "Ahmet",
                        "rating": 3.22,
                        "id": "3129281hasda91892312"
                    },
                    "id": "5fe86281a17abd0012d601e7"
                }
            ],
            "filterCriterias": [
                {
                    "name": "screenSize",
                    "displayName": "Screen Size",
                    "possibleValues": [
                        "5.5 Inch",
                        "6 Inch",
                        "5 Inch"
                    ]
                },
                {
                    "name": "RAM",
                    "displayName": "RAM",
                    "possibleValues": [
                        "4 GB",
                        "8 GB"
                    ]
                },
                {
                    "name": "diskSize",
                    "displayName": "Disk Size",
                    "possibleValues": [
                        "64 GB",
                        "128 GB"
                    ]
                }
            ]
        }
    }
}
```
### Change Password

Changes password of a user.

**Endpoint:** `/account-change-password` \
**Method:** `POST` \
**Authorization:** None \
**Parameters:** userType=customer&id=5fe79b54500d4000191358c5&password=3244892

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

### Update Profile Info

Updates information of a user.

**Endpoint:** `/account` \
**Method:** `POST` \
**Authorization:** None \
**Parameters:** userType=customer&email=jim.gmail@hotmail.com&id=5fe79b54500d4000191358c5&name=Jim&surname=Morrison&gender=male&phoneNumber=3244892

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

### Get Last Messages

**Endpoint:** `/messages/last` \
**Method:** `GET` \
**Authorization:** None \
**Parameters:** userType=customer&id=5fff448a04ba0e00144ec688

**Response:** 
```json
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "lastMessages": [
            {
                "user": {
                    "name": "Koray",
                    "userType": "customer",
                    "id": "5fff449804ba0e00144ec689"
                },
                "lastMessage": "Test message",
                "date": "2021-01-13T19:18:00.345Z"
            }
        ]
    }
}
```

### Get Messages

**Endpoint:** `/messages` \
**Method:** `GET` \
**Authorization:** None \
**Parameters:** id=5fff448a04ba0e00144ec688&userType=customer&withId=5fff449804ba0e00144ec689&withType=customer

**Response:** 
```json
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "messages": [
            {
                "message": "Test message",
                "date": "2021-01-13T19:18:00.345Z",
                "id": "5fff4768773c3e001488eb75",
                "user": {
                    "id": "5fff448a04ba0e00144ec688",
                    "name": "Koray",
                    "userType": "customer"
                }
            },
            {
                "message": "Test message",
                "date": "2021-01-13T19:17:28.002Z",
                "id": "5fff4748773c3e001488eb74",
                "user": {
                    "id": "5fff449804ba0e00144ec689",
                    "name": "Olcay",
                    "userType": "customer"
                }
            },
            {
                "message": "Test message",
                "date": "2021-01-13T19:16:31.660Z",
                "id": "5fff470fd3e781001467add6",
                "user": {
                    "id": "5fff449804ba0e00144ec689",
                    "name": "Olcay",
                    "userType": "customer"
                }
            },
            {
                "message": "Test message",
                "date": "2021-01-13T19:15:13.527Z",
                "id": "5fff46c1ac554e0013ce59e6",
                "user": {
                    "id": "5fff449804ba0e00144ec689",
                    "name": "Koray",
                    "userType": "customer"
                }
            },
            {
                "message": "Test message",
                "date": "2021-01-13T19:14:07.595Z",
                "id": "5fff467fa0a8ce00141ec450",
                "user": {
                    "id": "5fff449804ba0e00144ec689",
                    "name": "Koray",
                    "userType": "customer"
                }
            }
        ]
    }
}
```

## Socket Messaging

### Server URL
http://3.138.113.101:5003/

Server gets user id with this event.

**Event name:** `discover` \
**Parameters:** (payload, responseFn)

Payload: `{ "userType": "customer" | "vendor" | "admin", "id": "5ff37169542dbb00123390fd" }`

Response function: function (response) { // handle response}

**Response:** `{ "status": { "code": 200, "message": "OK" } }`

Send message

**Event name:** `message` \
**Parameters:** (payload, responseFn)

Payload: `{ "userType": "customer" | "vendor" | "admin", "id": "5ff37169542dbb00123390fd", "withType": "customer" | "vendor" | "admin", "withId": "5ff37169542dbb00123390fd", "message": "Some message" }`

Response function: function (response) { // handle response}

**Response:** `{ "status": { "code": 200, "message": "OK" } }`





## Vendor : Get Products

http://3.138.113.101:5003/

**Endpoint:** `/vendor/products` \
**Method:** `GET` \
**Authorization:** None \
**Parameters:** 600bdf7f496a03001ce0e071
**Body:**  {"categories": ["Earphone"]}  (You can filter by using other attributes as well)
** Example request: http://3.138.113.101:5003/vendor/products/600bdf7f496a03001ce0e071. (This id might not exist in deployed one.)

```
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "result": {
            "productList": [
                {
                    "category": [
                        "Electronics",
                        "Earphone"
                    ],
                    "sizes": [],
                    "colors": [],
                    "description": "Poweful sound & unique enjoyment!",
                    "name": "Sony Earphone XS-II",
                    "price": 400,
                    "originalPrice": 600,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074722117",
                    "rating": 4.3,
                    "brand": "Sony",
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "noiseCancelling",
                                    "value": "No"
                                }
                            ],
                            "stockValue": 38
                        }
                    ],
                    "vendor": {
                        "name": "Pablos",
                        "rating": 2.43,
                        "id": "3129281hasda91892312"
                    },
                    "id": "600bdf7f496a03001ce0e0b0"
                },
                {
                    "category": [
                        "Electronics",
                        "Earphone"
                    ],
                    "sizes": [],
                    "colors": [],
                    "description": "Poweful sound & unique enjoyment!",
                    "name": "Philips Earphone P-I",
                    "price": 400,
                    "originalPrice": 400,
                    "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074722318",
                    "rating": 4.1,
                    "brand": "Philips",
                    "productInfos": [
                        {
                            "attributes": [
                                {
                                    "name": "noiseCancelling",
                                    "value": "No"
                                }
                            ],
                            "stockValue": 31
                        }
                    ],
                    "vendor": {
                        "name": "Pablos",
                        "rating": 2.43,
                        "id": "3129281hasda91892312"
                    },
                    "id": "600bdf7f496a03001ce0e0b1"
                }
            ],
            "filterCriterias": [
                {
                    "name": "noiseCancelling",
                    "displayName": "Noise Cancelling",
                    "possibleValues": [
                        "No"
                    ]
                }
            ]
        }
    }
}
```

## Vendor : Update Products

http://3.138.113.101:5003/

**Endpoint:** `/vendor/products` \
**Method:** `PATCH` \
**Authorization:** None \
**Parameters:** 600bdf7f496a03001ce0e071
**Body:**  {"name": "Iphone 12"}  (You can change other first nested attributes as  well)
** Example request: http://3.138.113.101:5003/vendor/products/600bdf7f496a03001ce0e071. (This id might not exist in deployed one.)
```
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "result": {
            "category": [
                "Electronics",
                "Computers"
            ],
            "sizes": [],
            "colors": [],
            "_id": "600bdf7f496a03001ce0e0a2",
            "description": "Engineered for long-lasting performance. Comfortable confidence.",
            "name": "Macbook Pro",
            "price": 6000,
            "originalPrice": 6200,
            "imageUrl": "",
            "rating": 4.8,
            "brand": "Macbook",
            "productInfos": [
                {
                    "attributes": [
                        {
                            "name": "screenSize",
                            "value": "13 Inch"
                        },
                        {
                            "name": "RAM",
                            "value": "8 GB"
                        },
                        {
                            "name": "diskSize",
                            "value": "256 GB"
                        }
                    ],
                    "stockValue": 53
                },
                {
                    "attributes": [
                        {
                            "name": "screenSize",
                            "value": "13 Inch"
                        },
                        {
                            "name": "RAM",
                            "value": "8 GB"
                        },
                        {
                            "name": "diskSize",
                            "value": "512 GB"
                        }
                    ],
                    "stockValue": 29
                },
                {
                    "attributes": [
                        {
                            "name": "screenSize",
                            "value": "13 Inch"
                        },
                        {
                            "name": "RAM",
                            "value": "16 GB"
                        },
                        {
                            "name": "diskSize",
                            "value": "256 GB"
                        }
                    ],
                    "stockValue": 92
                },
                {
                    "attributes": [
                        {
                            "name": "screenSize",
                            "value": "13 Inch"
                        },
                        {
                            "name": "RAM",
                            "value": "16 GB"
                        },
                        {
                            "name": "diskSize",
                            "value": "512 GB"
                        }
                    ],
                    "stockValue": 46
                }
            ],
            "vendorId": "600bdf7f496a03001ce0e06e"
        }
    }
}
```

### Upload photo:
http://3.138.113.101:8080/

**Endpoint:** `/file` \
**Method:** `POST` \
**Authorization:** None \
**Request body form-data:** 

photoName(unused): file object
Response:
```js
{
  status: { code: 200, message: "Success" },
  data: {
    urls: ["https: //19283u9128ejjasidklasmdsa.com/tr"],
  },
}
```

### Recommendations:
http://3.138.113.101:8080/

**Endpoint:** `/products/recommendation` \
**Method:** `GET` \
**Authorization:** None \
**Request Params:**

userId: String,
type: alsoPurchased | alsoLiked

Response:
```js
{
    "status": {
        "code": 200,
        "message": "OK"
    },
    "data": {
        "productList": [
            {
                "category": [
                    "Electronics",
                    "Earphone"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "noiseCancelling",
                                "value": "No"
                            }
                        ],
                        "stockValue": 31
                    }
                ],
                "description": "Poweful sound & unique enjoyment!",
                "name": "Philips Earphone P-I",
                "price": 400,
                "originalPrice": 400,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074722318",
                "rating": 4.1,
                "brand": "Philips",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233913d"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 36
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 28
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 26
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 33
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 74
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 96
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 43
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 100
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 5
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "HP Pavilion Intel Pentium",
                "price": 3800,
                "originalPrice": 4500,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472025",
                "rating": 3.8,
                "brand": "HP",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233912f"
            },
            {
                "category": [
                    "Men",
                    "Shoes",
                    "Sneakers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "40"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 1
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "41"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 86
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "42"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 59
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "43"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 3
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "44"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 87
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "45"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 55
                    }
                ],
                "description": "Men colorful sneakers. You won't feel your shoes and make many miles with them.",
                "name": "Men Black and Red Sneakers",
                "price": 229.99,
                "originalPrice": 339.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465971013",
                "rating": 4.03,
                "brand": "Nike",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb001233910b"
            },
            {
                "category": [
                    "Cosmetics",
                    "Liquid Soap"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "aroma",
                                "value": "Rose"
                            }
                        ],
                        "stockValue": 7
                    },
                    {
                        "attributes": [
                            {
                                "name": "aroma",
                                "value": "Vanilla"
                            }
                        ],
                        "stockValue": 47
                    },
                    {
                        "attributes": [
                            {
                                "name": "aroma",
                                "value": "Strawberry"
                            }
                        ],
                        "stockValue": 45
                    }
                ],
                "description": "Quality liquid soap. 99.9% antibacterial.",
                "name": "Clean Liquid Soap",
                "price": 200.65,
                "originalPrice": 49.9,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789244670",
                "rating": 3.6,
                "aromas": [
                    "Rose",
                    "Vanilla",
                    "Strawberry"
                ],
                "brand": "Clean",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339115"
            },
            {
                "category": [
                    "Women Clothing",
                    "Dress"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 83
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 62
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 23
                    }
                ],
                "description": "Women shiny red dress, makes you the most attractive person in the party.",
                "name": "Women Red Dress",
                "price": 112.99,
                "originalPrice": 142.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465970811",
                "rating": 4,
                "brand": "Inci",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339109"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "14 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 96
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "14 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 82
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "Lenovo Thinkpad 381W0003QUS",
                "price": 3800,
                "originalPrice": 4000,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907471520",
                "rating": 4.2,
                "brand": "Lenovo",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339129"
            },
            {
                "category": [
                    "Men Clothing",
                    "Suits"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 61
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 60
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 14
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 42
                    }
                ],
                "description": "Smart casual black suits for events. Very comfortable and %100 cotton. This suits must be in every men's closet.",
                "name": "Men Black Suits",
                "price": 600.99,
                "originalPrice": 799.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146597015",
                "rating": 4.2,
                "brand": "Altinyildiz",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339103"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Cream"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "aroma",
                                "value": "Vanilla"
                            }
                        ],
                        "stockValue": 25
                    },
                    {
                        "attributes": [
                            {
                                "name": "aroma",
                                "value": "Strawberry"
                            }
                        ],
                        "stockValue": 47
                    }
                ],
                "description": "Best cream for handcare. Norwegian fishmen use this.",
                "name": "Handcare Cream",
                "price": 110.99,
                "originalPrice": 150.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245143",
                "rating": 4.25,
                "aromas": [
                    "Vanilla",
                    "Strawberry"
                ],
                "brand": "Neutrogena",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339118"
            },
            {
                "category": [
                    "Men Clothing",
                    "Bag",
                    "Backpack"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "70L"
                            },
                            {
                                "name": "color",
                                "value": "Green"
                            }
                        ],
                        "stockValue": 90
                    }
                ],
                "description": "Outdoor 60ml waterproof backpack. Have six different pockets in it.",
                "name": "Men Outdoor Large Backpack",
                "price": 70.99,
                "originalPrice": 100.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146597037",
                "rating": 3.59,
                "brand": "Decathlon",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339105"
            },
            {
                "category": [
                    "Women Clothing",
                    "Trousers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 48
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 18
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 28
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 31
                    }
                ],
                "description": "Very comfortable and nice looking trousers. Everyone will notice you with this.",
                "name": "Women Navy-Blue Smart Trousers",
                "price": 210.99,
                "originalPrice": 300.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146596983",
                "rating": 4.25,
                "brand": "Zara",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339101"
            },
            {
                "category": [
                    "Men Clothing",
                    "Trousers",
                    "Jeans"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 91
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 90
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 87
                    }
                ],
                "description": "100% Natural. 100% Nature Friendly. It will definitely look good on you. You won't regret buying this.",
                "name": "Men Nice Blue Jeans",
                "price": 110.99,
                "originalPrice": 140.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146597004",
                "rating": 4.42,
                "brand": "Jack & Jones",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339102"
            },
            {
                "category": [
                    "Women Clothing",
                    "Coat"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 38
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 57
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 9
                    }
                ],
                "description": "Women pink coat. It's very smart and very comfortable. 100% Cotton and totally eco-friendly.",
                "name": "Women Pink Coat",
                "price": 226.99,
                "originalPrice": 326.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465970912",
                "rating": 4,
                "brand": "Zara",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb001233910a"
            },
            {
                "category": [
                    "Cosmetics",
                    "Soap"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "White"
                            }
                        ],
                        "stockValue": 45
                    }
                ],
                "description": "Best soap in 78 countries.",
                "name": "Solid Soap",
                "price": 7.9,
                "originalPrice": 14.9,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245102",
                "rating": 4.86,
                "brand": "Haci Sakir",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339117"
            },
            {
                "category": [
                    "Cosmetics",
                    "Women",
                    "Makeup"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 5
                    },
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Maroon"
                            }
                        ],
                        "stockValue": 74
                    },
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 40
                    }
                ],
                "description": "Best lipstick ever.",
                "name": "Women Nice Lipstick",
                "price": 110.99,
                "originalPrice": 140.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245214",
                "rating": 4.42,
                "brand": "Loreal Paris",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339119"
            },
            {
                "category": [
                    "Cosmetics",
                    "Women",
                    "Perfume"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 23
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 70
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 24
                    }
                ],
                "description": "Smell like a bunch of flowers.",
                "name": "Flower Perfume",
                "price": 226.99,
                "originalPrice": 326.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892455412",
                "rating": 4,
                "brand": "Zara",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339121"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Cream"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 26
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 96
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 68
                    }
                ],
                "description": "Best cream for your hand.",
                "name": "Hand Cream",
                "price": 69.99,
                "originalPrice": 119.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892457317",
                "rating": 3.22,
                "brand": "Pact",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339126"
            },
            {
                "category": [
                    "Electronics",
                    "Headphone"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "noiseCancelling",
                                "value": "Yes"
                            }
                        ],
                        "stockValue": 41
                    }
                ],
                "description": "Poweful sound & unique enjoyment!",
                "name": "Marshall Major III ",
                "price": 2000,
                "originalPrice": 2000,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721312",
                "brand": "Marshall",
                "rating": 4.5,
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339137"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 6
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 68
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 32
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 55
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "ASUS D509DA",
                "price": 4000,
                "originalPrice": 4300,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907471983",
                "rating": 4.2,
                "brand": "Asus",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb001233912c"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 61
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 77
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 10
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 26
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 75
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 29
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 98
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 88
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 58
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "HP Stream Laptop",
                "price": 3800,
                "originalPrice": 4100,
                "imageUrl": "",
                "rating": 3,
                "brand": "HP",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339130"
            },
            {
                "category": [
                    "Women Clothing",
                    "Blouse"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 88
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 66
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 1
                    }
                ],
                "description": "%100 Silk. Will fit completely to your body. Make you look beautiful in your most special moments.",
                "name": "Pink Women Blouse",
                "price": 74.99,
                "originalPrice": 74.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146597026",
                "rating": 4.19,
                "brand": "Defacto",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339104"
            },
            {
                "category": [
                    "Women",
                    "Dress"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 49
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 76
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XL"
                            },
                            {
                                "name": "color",
                                "value": "Pink"
                            }
                        ],
                        "stockValue": 91
                    }
                ],
                "description": "Women pink causal dress. It's 100% cotton and comfortable.",
                "name": "Women Pink Causal Dress",
                "price": 114.99,
                "originalPrice": 144.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465971214",
                "rating": 4.46,
                "brand": "Zara",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233910c"
            },
            {
                "category": [
                    "Women Clothing",
                    "Bag",
                    "Handbag"
                ],
                "productInfos": [],
                "description": "Women Light Brown Handbag. It's very suitable for all your dresses and has six different pockets.",
                "name": "Women Light Brown Handbag",
                "price": 69.99,
                "originalPrice": 119.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465971617",
                "rating": 3.22,
                "brand": "Pact",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233910f"
            },
            {
                "category": [
                    "Men Clothing",
                    "Coat"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Brown"
                            }
                        ],
                        "stockValue": 97
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Brown"
                            }
                        ],
                        "stockValue": 86
                    }
                ],
                "description": "Men smart brown coat. It'll make you warm and look good. And it's 100% Cotton too.",
                "name": "Men Smart Brown Coat",
                "price": 449.99,
                "originalPrice": 459.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465971818",
                "rating": 2.94,
                "brand": "Boss",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339110"
            },
            {
                "category": [
                    "Cosmetics",
                    "Soap"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "White"
                            }
                        ],
                        "stockValue": 85
                    },
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Green"
                            }
                        ],
                        "stockValue": 37
                    }
                ],
                "description": "100% olive oil soap.",
                "name": "Olive oil soap",
                "price": 19.99,
                "originalPrice": 25.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245368",
                "rating": 3.97,
                "brand": "Duru",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233911d"
            },
            {
                "category": [
                    "Electronics",
                    "Phones"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "6 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "64 GB"
                            }
                        ],
                        "stockValue": 95
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "6 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "128 GB"
                            }
                        ],
                        "stockValue": 95
                    }
                ],
                "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                "name": "Samsung S10",
                "price": 4500,
                "originalPrice": 5000,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472078",
                "rating": 4.4,
                "brand": "Samsung",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339133"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Cream"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 75
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 61
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 34
                    }
                ],
                "description": "You will get rid of all your blackheads.",
                "name": "Ordinary blackheads cream",
                "price": 229.99,
                "originalPrice": 329.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892458119",
                "rating": 4.99,
                "brand": "Ordinary",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339128"
            },
            {
                "category": [
                    "Electronics",
                    "Phones"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "64 GB"
                            }
                        ],
                        "stockValue": 47
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "128 GB"
                            }
                        ],
                        "stockValue": 94
                    }
                ],
                "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                "name": "Samsung S7",
                "price": 4500,
                "originalPrice": 5000,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472099",
                "rating": 3.5,
                "brand": "Samsung",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339134"
            },
            {
                "category": [
                    "Electronics",
                    "Phones"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "64 GB"
                            }
                        ],
                        "stockValue": 42
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "128 GB"
                            }
                        ],
                        "stockValue": 45
                    }
                ],
                "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                "name": "Iphone 6",
                "price": 5200,
                "originalPrice": 5500,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721211",
                "rating": 4,
                "brand": "Apple",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339136"
            },
            {
                "category": [
                    "Electronics",
                    "Headphone"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "noiseCancelling",
                                "value": "No"
                            }
                        ],
                        "stockValue": 52
                    }
                ],
                "description": "Poweful sound & unique enjoyment!",
                "name": "Sony Headphones XC-II",
                "price": 1500,
                "originalPrice": 1700,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721815",
                "rating": 4.3,
                "brand": "Sony",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb001233913a"
            },
            {
                "category": [
                    "Electronics",
                    "Earphone"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "noiseCancelling",
                                "value": "No"
                            }
                        ],
                        "stockValue": 38
                    }
                ],
                "description": "Poweful sound & unique enjoyment!",
                "name": "Sony Earphone XS-II",
                "price": 400,
                "originalPrice": 600,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074722117",
                "rating": 4.3,
                "brand": "Sony",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb001233913c"
            },
            {
                "category": [
                    "Men Clothing",
                    "Trousers",
                    "Jeans"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 93
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 14
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 19
                    }
                ],
                "description": "Men Ripped Black Jeans. 100% Cotton and comfortable. It's modern look will make you better.",
                "name": "Men Black Ripped Jeans",
                "price": 139.99,
                "originalPrice": 169.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465971315",
                "rating": 4.5,
                "brand": "Jack & Jones",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb001233910d"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Shower Gel"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 18
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 53
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 60
                    }
                ],
                "description": "100% Olive Oil shower gel.",
                "name": "Olive oil shower gel",
                "price": 12.99,
                "originalPrice": 12.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892454910",
                "rating": 4.63,
                "brand": "Palmolive",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233911f"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 96
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "15 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 71
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "ASUS X540UA CORE",
                "price": 4000,
                "originalPrice": 4300,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907471912",
                "rating": 4.2,
                "brand": "Asus",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb001233912b"
            },
            {
                "category": [
                    "Electronics",
                    "Phones"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5.5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "64 GB"
                            }
                        ],
                        "stockValue": 21
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5.5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "4 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "128 GB"
                            }
                        ],
                        "stockValue": 18
                    }
                ],
                "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                "name": "Samsung S8",
                "price": 2800,
                "originalPrice": 3000,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472046",
                "rating": 4,
                "brand": "Samsung",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339131"
            },
            {
                "category": [
                    "Electronics",
                    "Phones"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5.5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "64 GB"
                            }
                        ],
                        "stockValue": 54
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5.5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "128 GB"
                            }
                        ],
                        "stockValue": 74
                    }
                ],
                "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                "name": "Samsung S9",
                "price": 4000,
                "originalPrice": 4200,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472057",
                "rating": 4.4,
                "brand": "Samsung",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339132"
            },
            {
                "category": [
                    "Women Clothing",
                    "Coat"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 50
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 15
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 57
                    }
                ],
                "description": "Women Grey Coat. It's designed for your work life. But you can use it in any night-out too.",
                "name": "Women Grey Coat",
                "price": 229.99,
                "originalPrice": 3229.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465971919",
                "rating": 4.99,
                "brand": "Pact",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339111"
            },
            {
                "category": [
                    "Cosmetics",
                    "Women",
                    "Perfume"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 84
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 35
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 25
                    }
                ],
                "description": "Nobody can resist this perfume's charm.",
                "name": "Chanel Women Perfume",
                "price": 789.99,
                "originalPrice": 989.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245286",
                "rating": 4.7,
                "brand": "Chanel",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233911b"
            },
            {
                "category": [
                    "Men Clothing",
                    "Bag",
                    "Backpack"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "20L"
                            },
                            {
                                "name": "color",
                                "value": "Green"
                            }
                        ],
                        "stockValue": 68
                    }
                ],
                "description": "Men casual 20L backpack. It's smart and very useful.",
                "name": "Men Casual Grey Backpack",
                "price": 89.99,
                "originalPrice": 111.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146597058",
                "rating": 3.97,
                "brand": "LC Waikiki",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339106"
            },
            {
                "category": [
                    "Men Clothing",
                    "T-shirt"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 57
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 31
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 92
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 20
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XL"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 20
                    }
                ],
                "description": "Men casual slim-fit black t-shirt. It will look perfect on you.",
                "name": "Men Black Casual T-shirt",
                "price": 54.99,
                "originalPrice": 79.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465970710",
                "rating": 4.63,
                "brand": "Koton",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339108"
            },
            {
                "category": [
                    "Women Clothing",
                    "Blouse"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Orange"
                            }
                        ],
                        "stockValue": 26
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Orange"
                            }
                        ],
                        "stockValue": 88
                    }
                ],
                "description": "Nice orange blouse. It's a causal and comfortable product you'll use in daily life.",
                "name": "Women Orange Casual Blouse",
                "price": 110.97,
                "originalPrice": 180.12,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146596972",
                "rating": 4.86,
                "materials": [
                    "Cotton",
                    "Polyester"
                ],
                "brand": "Coco Chanel",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339100"
            },
            {
                "category": [
                    "Women Clothing",
                    "Shoes",
                    "Sneakers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "42"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 63
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "43"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 7
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "44"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 7
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "45"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 45
                    }
                ],
                "description": "Black and white women sneakers. Really comfortable and lightweight.",
                "name": "Nike Black And White Women Sneakers",
                "price": 200.65,
                "originalPrice": 422.18,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146596750",
                "rating": 1.8243567855641214,
                "materials": [
                    "Polyester",
                    "Cotton"
                ],
                "brand": "Nike",
                "__v": 1,
                "colors": [],
                "sizes": [],
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb00123390fe"
            },
            {
                "category": [
                    "Men Clothing",
                    "Suits"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 37
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 58
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 66
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 45
                    }
                ],
                "description": "Men smart slim-fit suits. This suits will totally give you a raise in your company.",
                "name": "Men Smart Slim-fit Suits",
                "price": 15.99,
                "originalPrice": 15.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465971416",
                "rating": 3.89,
                "brand": "Damat",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233910e"
            },
            {
                "category": [
                    "Cosmetics",
                    "Men",
                    "Perfume"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 30
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 43
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 86
                    }
                ],
                "description": "Best perfume in the world.",
                "name": "Hermes Men Perfume",
                "price": 600.99,
                "originalPrice": 799.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245245",
                "rating": 4.8,
                "brand": "Hermes",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb001233911a"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Cream"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 19
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 86
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 21
                    }
                ],
                "description": "Face cream for tender skins.",
                "name": "Face skin care cream",
                "price": 89.99,
                "originalPrice": 119.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.us-east-2.amazonaws.com/images/16089789245449",
                "rating": 4.37,
                "brand": "Neutrogena",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233911e"
            },
            {
                "category": [
                    "Cosmetics",
                    "Men",
                    "Perfume"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 12
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 20
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 35
                    }
                ],
                "description": "Smells like teen spirit.",
                "name": "Fresh perfume",
                "price": 139.99,
                "originalPrice": 169.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892456315",
                "rating": 4.5,
                "brand": "Invictus",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339124"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 53
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 29
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 92
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 46
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "Macbook Pro",
                "price": 6000,
                "originalPrice": 6200,
                "imageUrl": "",
                "rating": 4.8,
                "brand": "Macbook",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb001233912e"
            },
            {
                "category": [
                    "Electronics",
                    "Phones"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "64 GB"
                            }
                        ],
                        "stockValue": 39
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "5 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "128 GB"
                            }
                        ],
                        "stockValue": 23
                    }
                ],
                "description": "Uncover the Ultimate Design. Beauty Beyond the Visual",
                "name": "Iphone 8",
                "price": 4700,
                "originalPrice": 5000,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721010",
                "rating": 4.8,
                "brand": "Apple",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb0012339135"
            },
            {
                "category": [
                    "Women",
                    "Coat"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 74
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 55
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 40
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 88
                    }
                ],
                "description": "Women Grey Thermal Coat. It'll make you warm no matter the weather is like.",
                "name": "Women Thermal Grey Coat",
                "price": 123.32,
                "originalPrice": 155.32,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465972222",
                "rating": 3.34,
                "brand": "Uniqlo",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339114"
            },
            {
                "category": [
                    "Women Clothing",
                    "Shoes",
                    "Sneakers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "38"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 13
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "39"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 38
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "40"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 63
                    }
                ],
                "description": "Women adidas shoes. It's most classic sneakers of adidas and proved itself since 2001.",
                "name": "Women Adidas Black and White Sneakers",
                "price": 253.99,
                "originalPrice": 353.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465972020",
                "rating": 4.92,
                "brand": "Adidas",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339112"
            },
            {
                "category": [
                    "Men Clothing",
                    "Shoes",
                    "Sneakers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "40"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 32
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "41"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 15
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "42"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 42
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "43"
                            },
                            {
                                "name": "color",
                                "value": "Grey"
                            }
                        ],
                        "stockValue": 20
                    }
                ],
                "description": "Grey men sneakers. You won't even notice that you wear shoes. 100% Cotton.",
                "name": "Nike Gray Men Sneakers",
                "price": 229.29,
                "originalPrice": 469.67,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146596951",
                "rating": 3.435562167211936,
                "materials": [
                    "Cotton",
                    "Polyester"
                ],
                "brand": "Nike",
                "__v": 1,
                "colors": [],
                "sizes": [],
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb00123390ff"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Serum"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 96
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 54
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 50
                    }
                ],
                "description": "Best serum for your skin.",
                "name": "Skin serum",
                "price": 49.99,
                "originalPrice": 59.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892457718",
                "rating": 1.2282088630047459,
                "brand": "Loreal",
                "__v": 1,
                "colors": [],
                "sizes": [],
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339127"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "14 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 71
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "14 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "1024 GB"
                            }
                        ],
                        "stockValue": 6
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "Asus Zenbook",
                "price": 4000,
                "originalPrice": 4100,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907471881",
                "rating": 4.2,
                "brand": "Asus",
                "vendor": {
                    "name": "JohnsShop",
                    "rating": 4.23,
                    "id": "5ff37169542dbb00123390fa"
                },
                "id": "5ff37169542dbb001233912a"
            },
            {
                "category": [
                    "Electronics",
                    "Earphone"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "noiseCancelling",
                                "value": "No"
                            }
                        ],
                        "stockValue": 89
                    }
                ],
                "description": "Poweful sound & unique enjoyment!",
                "name": "Apple Earbuds II",
                "price": 750,
                "originalPrice": 800,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721916",
                "rating": 4.7,
                "brand": "Apple",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb001233913b"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Cream"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 9
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 49
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 85
                    }
                ],
                "description": "Best anti-aging kit.",
                "name": "Monat anti-aging kit.",
                "price": 214.99,
                "originalPrice": 254.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892456014",
                "rating": 4.46,
                "brand": "Monat",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339123"
            },
            {
                "category": [
                    "Electronics",
                    "Headphone"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "noiseCancelling",
                                "value": "No"
                            }
                        ],
                        "stockValue": 83
                    }
                ],
                "description": "Poweful sound & unique enjoyment!",
                "name": "Marshall Headphones M-ACCS-00152",
                "price": 1500,
                "originalPrice": 1700,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721513",
                "rating": 4.3,
                "brand": "Marshall",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339138"
            },
            {
                "category": [
                    "Cosmetics",
                    "Women",
                    "Makeup"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 23
                    }
                ],
                "description": "Makeup kit. Shine like a pearl.",
                "name": "Maybelline Makeup Kit",
                "price": 229.29,
                "originalPrice": 469.67,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245061",
                "rating": 3.78,
                "brand": "Maybelline",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339116"
            },
            {
                "category": [
                    "Cosmetics",
                    "Women",
                    "Makeup"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Red"
                            }
                        ],
                        "stockValue": 73
                    },
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Maroon"
                            }
                        ],
                        "stockValue": 89
                    },
                    {
                        "attributes": [
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 82
                    }
                ],
                "description": "Permanent lipstick, permanent beauty.",
                "name": "Women Lipstick",
                "price": 70.99,
                "originalPrice": 100.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089789245317",
                "rating": 3.59,
                "brand": "Flormar",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233911c"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Cream"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 11
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 53
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 26
                    }
                ],
                "description": "Your skin will shine.",
                "name": "Pinky skincare kit.",
                "price": 112.99,
                "originalPrice": 142.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892455211",
                "rating": 4,
                "brand": "Pinky",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339120"
            },
            {
                "category": [
                    "Electronics",
                    "Headphone"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "noiseCancelling",
                                "value": "No"
                            }
                        ],
                        "stockValue": 39
                    }
                ],
                "description": "Poweful sound & unique enjoyment!",
                "name": "Sennheiser Headphones SS44",
                "price": 1200,
                "originalPrice": 1500,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160899074721614",
                "rating": 4.3,
                "brand": "Sennheiser",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339139"
            },
            {
                "category": [
                    "Women",
                    "Trousers",
                    "Jeans"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 14
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "M"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 99
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "L"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 17
                    }
                ],
                "description": "Women blue jeans. Comfortable and 100% Cotton. Because you always need to be moving, and you don't need to feel your trousers.",
                "name": "Women Casual Blue Jeans",
                "price": 89.99,
                "originalPrice": 119.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089146597069",
                "rating": 4.37,
                "brand": "Koton",
                "vendor": {
                    "name": "Pablos",
                    "rating": 2.43,
                    "id": "5ff37169542dbb00123390fd"
                },
                "id": "5ff37169542dbb0012339107"
            },
            {
                "category": [
                    "Men Clothing",
                    "T-shirt"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "XS"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 97
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "S"
                            },
                            {
                                "name": "color",
                                "value": "Blue"
                            }
                        ],
                        "stockValue": 27
                    }
                ],
                "description": "100% Natural. 100% Nature Friendly. It will definitely look good on you. You won't regret buying this.",
                "name": "Men Casual Blue T-shirt",
                "price": 79.99,
                "originalPrice": 99.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160891465972121",
                "rating": 4.49,
                "brand": "Kappa",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb0012339113"
            },
            {
                "category": [
                    "Cosmetics",
                    "Skincare",
                    "Cream"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            }
                        ],
                        "stockValue": 85
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            }
                        ],
                        "stockValue": 8
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            }
                        ],
                        "stockValue": 34
                    }
                ],
                "description": "Best skin cream produced ever.",
                "name": "Kiehl's skincare kit",
                "price": 229.99,
                "originalPrice": 339.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892455713",
                "rating": 4.03,
                "brand": "Kiehl's",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339122"
            },
            {
                "category": [
                    "Cosmetics",
                    "Soap"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "75 ml"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 46
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "80 ml"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 97
                    },
                    {
                        "attributes": [
                            {
                                "name": "size",
                                "value": "90 ml"
                            },
                            {
                                "name": "color",
                                "value": "Black"
                            }
                        ],
                        "stockValue": 57
                    }
                ],
                "description": "Best soap for coronavirus.",
                "name": "Liquid Soap",
                "price": 15.99,
                "originalPrice": 15.99,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/160897892456816",
                "rating": 3.89,
                "brand": "Activex",
                "vendor": {
                    "name": "Ahmet",
                    "rating": 2.5442046283940742,
                    "id": "5ff37169542dbb00123390fb"
                },
                "id": "5ff37169542dbb0012339125"
            },
            {
                "category": [
                    "Electronics",
                    "Computers"
                ],
                "productInfos": [
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 93
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "8 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 2
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "256 GB"
                            }
                        ],
                        "stockValue": 45
                    },
                    {
                        "attributes": [
                            {
                                "name": "screenSize",
                                "value": "13 Inch"
                            },
                            {
                                "name": "RAM",
                                "value": "16 GB"
                            },
                            {
                                "name": "diskSize",
                                "value": "512 GB"
                            }
                        ],
                        "stockValue": 4
                    }
                ],
                "description": "Engineered for long-lasting performance. Comfortable confidence.",
                "name": "Macbook Air",
                "price": 6000,
                "originalPrice": 6200,
                "imageUrl": "https://elasticbeanstalk-us-east-2-334058266782.s3.amazonaws.com/images/16089907472004",
                "rating": 4.6,
                "brand": "Macbook",
                "vendor": {
                    "name": "AyseTeyze",
                    "rating": 1.471203743810447,
                    "id": "5ff37169542dbb00123390fc"
                },
                "id": "5ff37169542dbb001233912d"
            }
        ]
    }
}
```
