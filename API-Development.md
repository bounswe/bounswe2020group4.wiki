# Abstract

This page is intended to be a guideline for our process of development APIs during the whole project. This page is going to be improved as our general knowledge of API increases.

## What is API?
API is the abbreviation of the _Application Programming Interface_. APIs are generally used for exchanging data and services among applications. Therefore they act a role as a connector between applications. <br>

The most common analogy of the way APIs work is the Customer-Waiter-Kitchen example. According to this scenario, a customer arrives at a restaurant and orders a meal to the waiter. Then the waiter goes to the kitchen and comes back after a while and serves the meal to the customer. The customer does not need to worry about what is going on in the kitchen. He doesn't need to worry about remaining ingredients or how to cook. The kitchen handles those things a the waiter conveys the order from the customer to the kitchen.<br>

![Waiter analogy image](https://1.bp.blogspot.com/-hkAAWGnvqow/XOllVj9QoQI/AAAAAAAAHo4/TTc4---NCu8RNsb_eV4Ejeg0xfBh4w3awCEwYBhgL/s1600/api4.png)

In this analogy, the customer and the kitchen are two different applications and the waiter is the API that provides data and service exchange between those two applications. <br>

Customer Application wants some service (the meal) and provides some data (the order) in a well-known format. For instance, the customer has to pick a meal that is present on the menu (request). Likewise, while providing data to APIs, the data must be in a format that API can understand (ie. a JSON Object). This is why APIs have documents like the menus in the restaurant. You can discover the document of Github API as an example, [here](https://developer.github.com/v3/guides/getting-started/). <br>

The waiter (API) goes to the kitchen and conveys the order and after a while comes the kitchen produces the meal (the service) and the waiter delivers the meal the customer (response). <br>

To conclude, APIs provide a request-response cycle between applications (order-meal cycle in the customer-kitchen analogy). Therefore, developers are able to use services they are not experts on. <br>

You can find an [advertisement](https://youtu.be/s7wmiS2mSXY) by MuleSoft, describing the waiter analogy. 

## What is RESTful API?

RESTful API is an architectural style that is a subset of APIs. REST APIs connect the applications on the web and REST is becoming the standard for building web APIs according to [here](https://www.freelancinggig.com/blog/2018/11/02/what-is-the-difference-between-api-and-rest-api/). <br>

The feature making RESTful API that powerful is using the HTTP protocol. While developing an API, the developer must specify the protocol of the API. However, since REST is using HTTP, there is no need to install any additional library.
Also, REST my return the data in the format of YAML, JSON, XML, and others. <br>

## How to use an API?

There are dozens of APIs developed and ready to use on the web. The developer provides you a key and you send requests to the server of that API using that key so that they can understand who is using their service. The main functionality of the key is security and of course to be able to charge users :). Some of them are free or are needed to be purchased or provides limited access for the free version or totally free for academic purposes, etc.. <br>

For example, when you sign up to [Google Developer Console](https://console.developers.google.com/apis) that you can find Google APIs, Google gives you 300$ credit for the beginning. After consuming the credit, your account may send a limited amount of query (request) in a certain amount of time (ie. 10 queries per hour). Another example is Twitter API. Once you apply for the [developer account](https://developer.twitter.com/en/apply-for-access) they ask you to answer a set of questions and link your Twitter account and then they return you via e-mail after they evaluate your application. You can check the [pricing](https://developer.twitter.com/en/pricing) of the Twitter API. <br>

Embedding the API to your project is done by using the document of the API. Every API has its own document for this purpose. On the other hand, since most of the APIs using RESTful API style, their format does not vary much, only the content changes. <br>

## What is the Endpoint?

The endpoint is the server-side end of the request-response cycle. Endpoints generally contain a URL and the API sends a request to this URL. The key provided by the developer, generally concatenated to the endpoint URL, but other types of authentications are available, of course.


### References:

1. [API vs RESTfulAPI](https://www.freelancinggig.com/blog/2018/11/02/what-is-the-difference-between-api-and-rest-api/)
2. [MuleSoft Advertisement](https://youtu.be/s7wmiS2mSXY)
3. [Endpoints](https://smartbear.com/learn/performance-monitoring/api-endpoints/)