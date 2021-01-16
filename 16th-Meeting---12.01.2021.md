## Time & Location
* December 30th 2020, 20:30
* Zoom

## Attendees
- [x] Alperen Bağ
- [x] Berkay Alkan
- [x] Berke Can Gürer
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
- Talking about endpoint requests and responses

## Final Milestone Endpoints

### Report comment from customer side: /report_comment
- Comment id string
- Report message string

### Report product endpoint from customer side: /report_product
- Product id string
- Report message string

### See reports as admin endpoint: /admin/reported_comments 
List of

- Report id string
- Product Model
- Report message string

### See report comments as admin endpoint: /admin/reported_product List of
- Report id string
- Comment Model
- Report message string

### Ban: (Remove everything of that user(comments, products) from that site) /admin/ban
- User id string
- Reason
- Customer type string

### Remove product: /admin/remove_product
- Product id string

### Remove comment: /admin/remove_comment
- Comment id string

### Vendor, See products: /vendor/products List of
- Product Model

### Update product: /vendor/update_product
- Product Model

### Add Product: /vendor/add_product
- Product Model

### Get Messages: GET /messages?userId=123912u312&withId=129382u1312
```js
{
  status: {
    message: "Success",
    code: 200,
  },
  data: {
    messages: [
      {
        sender: "Koray",
        receiver: "Olcay",
        message: "Test message",
        Date: Date(),
      },
      {
        sender: "Olcay",
        receiver: "Koray",
        message: "Test message",
        Date: Date(),
      },
    ],
  },
}
```

### Get orders response: 
- Total earning (vendor get orders)
List of
- Order status (cancelled by vendor, customer)
- Order model

### Login response:

- status: not verified, verified, banned field to login

### Checkout response if user is not verified:
```json
{
code: 500
messafe: USER_NOT_VERIFIED
}	
```

### Upload photo:
Request body form-data:
  photoName(unused): file object
Response:
```json
{
  status: { code: 200, message: "Success" },
  data: {
    urls: ["https: //19283u9128ejjasidklasmdsa.com/tr"],
  },
}
```

## Other decisions
- Sign in with google endpoint will be defined after a research
- Backend will handle the password encryption
- Firebase will be used in notifications
- Vendor address change can be handled in profile update endpoint
- For verification, mail link will redirect user to our website. Frontend will send the verification request.
