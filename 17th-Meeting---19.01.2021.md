## Time & Location
* January 19th 2021, 15:00
* Zoom

## Attendees
- [x] Alperen Bağ
- [x] Berkay Alkan
- [x] Berke Can Gürer
- [x] Burak Çuhadar
- [ ] Çağrı Çiftçi
- [x] Emre Girgin
- [x] Eylül Yalçınkaya
- [x] Koray Çetin
- [ ] Mehmet Erdinç Oğuz
- [x] Meriç Üngör
- [ ] Muhammed Olcayto Türker
- [x] Veli Can Ünal

## Agenda
- Preparing for the final milestone & presentation
- Going over all tasks (ongoing, to-be-implemented, etc.)
- Talking about a mongoose problem (see below)
- General communication about frontend-backend integration
- Activity Streams!

## Going Over Current Backend Tasks
- Socket Messaging
- List messages
- Notification

- Cancel product in order
- Displaying vendor orders
- Customer return order
- Google sign-in
- Semantic search (synonyms)

- Email verification
- Report comment
- Forgot password
- Report product

- See / filter / sort products as vendor
- Update product info as vendor
- Ban / remove any type of user as admin
- See complaint as admin (product, comment)
- Delete product

## Other Backend Tasks
- Endpoint for: Updating/canceling products (individual products, not orders)
- Updating the API page on wiki

## Mongoose Problem
- Mongoose has a bug that prevents nested objects to be updated.
- Possible solution: String-ify objects?
- Possible solution: Updating full objects wholesale?
- Possible solution: Reverting to previous mongoose version?
- Backend will discuss which alternative should be used.
- To do: Open a piazza post to notify the class & see if anyone encountered this before.

## Testing?
- Backend is already testing.
- Frontend (Web & Android) should look into testing tools (if time permits).

## Tasks (Ongoing)
- Admin - ban, remove
- Remaining vendor features (see [15th meeting](15th-Meeting---05.01.2021) for more details)
- Email verification
- Google sign-in
- Password encryption
- Cancel/return order
- Report comments

- Messaging
- Notifications (see below)

## Tasks (Looking into / Still on the docket)
- Semantic Search (backend)
- Recommendations (backend) (if time permits)

## Notifications
- Should be implemented for a case like price change
- No need to use Firebase
- Standardize with Activity Stream (W3C Standard) (see below for details)

Other relevant requirements:

- Customers shall be able to choose notified if the price of a wishlisted product changes.
- Customers shall be able to choose notified if a product that is out of stock is available again.
- Customers shall be notified when the order is delivered.
- Vendors shall be notified if an order is canceled.

## Activity Stream Resources
- [Medium Article](https://medium.com/@jasnell/activity-streams-2-0-70881f866935)
- [Activity Vocabulary](https://www.w3.org/TR/2017/REC-activitystreams-vocabulary-20170523/)
- [ActivityStreams 2.0 Terms](https://www.w3.org/ns/activitystreams)

## Our Activity Streams Protocol (Format / Usage)
```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "summary": "BUYO Notifications",
  "type": "Collection",
  "totalItems": 2,
  "items": [
    {
      "type": "Update",
      "name": "Discount",
      "startTime": "2014-12-31T23:00:00-08:00",
      "summary": "<vendor>'s <productName> price dropped from <originalPrice> to <price>",
      "actor": {
    		"type": "Organization",
                "name": <vendor_name>,
    		"id": "<vendor_id>"
  		},
      "target": "<product_id>",
    },
    {
      "type": "Update",
      "name": "Cancel Order",
      "startTime": "2014-12-31T23:00:00-08:00",
      "summary": "Your order <order_id> is cancelled by the customer!",
      "actor": {
    		"type": "Person",
                "name": <customer_email>,
    		"id": "<customer_id>"
  		},
      "target": "<order_id>",
    }
  ]
}
```

## Next Scenario Meeting
- Sunday
