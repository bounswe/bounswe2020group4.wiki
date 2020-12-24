### Time & Location
* December 22th 2020, 21.00
* Zoom

### Attendees
- [x] Çağrı Çiftçi
- [x] Mehmet Erdinç Oğuz
- [x] Veli Can Ünal

### Questions/Requirements
* How we should design our Payment Flow System?
* What should we return for product information in product page & card page?
* How can we manage the product attributes?
* How should we organize our database?
* Which features can be used in there?


### Decisions

* We will return stock value for every attribute in product page
* We will return quantity value in the card page. We wont return any stock value because it might be confusing
* Our product attributes will be like this at the product page : 

product {
	..
	..
	productInfos: [
		{     
			attributes {
		    	color: "red" 
		    	size: "L" 	
			}
			stockValue: 45 
		},
		{
			attributes {
				color: "gray"
				size: "S"
			}
			stockValue: 32
		}
	]
}

* The system will group same products in the card page.
* The system wont let anyone to purchase out of stock products
