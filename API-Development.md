# Abstract

This page is intended to be a guideline for our process of development APIs during the whole project. This page is going to be improved as our general knowledge of API increases.

## What is API?
API is the abbreviation of the _Application Programming Interface_. APIs are generally used for exchanging data and services among applications. Therefore they act a role as a connector between applications. <br>

The most common analogy of the way APIs work is the Customer-Waiter-Kitchen example. According to this scenario, a customer arrives at a restaurant and orders a meal to the waiter. Then the waiter goes to the kitchen to convey the order and comes back after a while, and serves the meal to the customer. The customer does not need to worry about what is going on in the kitchen. He doesn't need to worry about remaining ingredients or how to cook, either. The kitchen handles those things by the order the waiter conveyed to the kitchen.<br>

![Waiter analogy image](https://1.bp.blogspot.com/-hkAAWGnvqow/XOllVj9QoQI/AAAAAAAAHo4/TTc4---NCu8RNsb_eV4Ejeg0xfBh4w3awCEwYBhgL/s1600/api4.png)

In this analogy, the customer and the kitchen are two different applications and the waiter is the API that provides data and service exchange between those two applications. <br>

Customer Application wants some service (the meal) and provides some data (the order) in a well-known format. For instance, the customer has to pick a meal (request) that is present on the menu. Likewise, while providing data to APIs, the data must be in a format that API can understand (ie. a JSON Object). This is why APIs have documents like the menus in the restaurant. You can discover the document of Github API as an example, [here](https://developer.github.com/v3/guides/getting-started/). <br>

The waiter (API)conveys the order to the kitchen and after a while, the kitchen prepares the meal (the service) and the waiter delivers the meal to the customer (response). <br>

Likewise, when a client application sends a request using an API, that API fetches the desired data from an endpoint and returns that data to the client as a response. <br>

To conclude, APIs provide a request-response cycle between two applications (order-meal cycle in the customer-kitchen analogy). Therefore, developers can use services they are not experts on. <br>

You can find an [advertisement](https://youtu.be/s7wmiS2mSXY) by MuleSoft, describing the waiter analogy. 

## What is RESTful API?

RESTful API is an architectural style that is a subset of APIs. REST APIs connect the applications on the web and REST is becoming the standard for building web APIs according to [here](https://www.freelancinggig.com/blog/2018/11/02/what-is-the-difference-between-api-and-rest-api/). <br>

The feature making RESTful API that powerful is using the HTTP protocol. While developing an API, the developer must specify the protocol of the API. However, since REST is using HTTP, there is no need to install any additional library.
Also, REST may return the data in the format of YAML, JSON, XML, and others. <br>

Most of the APIs on the web are RESTful APIs. <br>

## How to use an API?

There are dozens of APIs developed and ready to use on the web. The developer provides you a key and you send requests to the server of that API using that key so that they can understand who is using their service. The main functionality of the key is security and of course to be able to charge users :). Some of them are free or are needed to be purchased or provides limited access for the free version or free for academic purposes, etc.. <br>

For example, when you sign up to [Google Developer Console](https://console.developers.google.com/apis) that you can find Google APIs, Google gives you 300$ credit for the beginning. After consuming the credit, your account may send a limited amount of query (request) in a certain amount of time (ie. 10 queries per hour). Another example is Twitter API. Once you apply for the [developer account](https://developer.twitter.com/en/apply-for-access) they ask you to answer a set of questions and want you to link your Twitter account and then they return you via e-mail after they evaluate your application. You can check the [pricing](https://developer.twitter.com/en/pricing) of the Twitter API. <br>

Embedding the API to your project is done by using the document of the API. Every API has its document for this purpose. On the other hand, since most of the APIs using RESTful API style, their format does not vary much, only the content changes. <br>

Here is an example of Google Timezone API. The following example requests the time zone data for Washington, DC, USA, on March 15, 2016, in JSON format: <br>


```python
import requests
timezone_url = 'https://maps.googleapis.com/maps/api/timezone/json?location=38.908133,-77.047119&timestamp=1458000000&key=YOUR_API_KEY'
req = requests.request(method = 'GET', url = timezone_url)
```
As you can observe the location values of the request are embedded into the URL but it is not a must. Values can be passed as a parameter to the `request` function. <br>

`url` parameter is the URL of the endpoint and we use `method = 'GET'` since we want to _get_ a response. <br>

`req.json()` returns something like this: <br>

``` python
{
   "dstOffset" : 3600,
   "rawOffset" : -18000,
   "status" : "OK",
   "timeZoneId" : "America/New_York",
   "timeZoneName" : "Eastern Daylight Time"
}
```

You can check the documentation itself [here](https://developers.google.com/maps/documentation/timezone/start?hl=en_US).

## What is the Endpoint?

The endpoint is the server-side end of the request-response cycle. Endpoints generally contain a URL and the API sends a request to this URL. The key provided by the developer, generally concatenated to the endpoint URL, but other types of authentications are available, of course. <br>

The URL of the endpoint of the example given above is the `timezone_url` variable, for instance. <br>

## How to develop your own API?
To develop an API, we need a set of tools and a specification(aka. API description language). There are several API description languages. We are going to examine an example. <br>

[Open API](https://www.openapis.org/) is a specification for describing an API. Meaning that it is like a programming language. The developer specifies the properties of the API using an API Description Language (aka. specification). You can check the syntax of OpenAPI from [Swagger](https://swagger.io/specification/) or its own [website](http://spec.openapis.org/oas/v3.0.3). <br>

On the other hand, [Swagger](https://swagger.io/) is a web site providing [tools](https://swagger.io/tools/) for developing API with OpenAPI. Another example that falls into the same category as Swagger is [RAML](https://raml.org/). RAML has its own specification which is documented [here](https://github.com/raml-org/raml-spec/blob/master/versions/raml-10/raml-10.md/). Similarly, [API Blueprint](https://apiblueprint.org/) has its own specification called as [API Blueprint Language](https://apiblueprint.org/documentation/specification.html). For further comparison, you can check the slide over [here](https://www.slideshare.net/SOA_Software/api-description-languages), comparing Swagger and RAML mainly.

APIs are often created before any code is written. ("API First")

The platforms like Swagger, RAML, and API Blueprint provides a blueprint for your API. You specify the functionalities of your API using the _specification_ (API Description Language) of the platform you are developing on (ie. Swagger). Then the platform allows you to export your API as SDK in any programming languages like Java or Python.

Here is a screenshot to analyze:

![Swagger SS](https://github.com/egirgin/kaggle_competition_trendyol/blob/master/swagger.JPG)

The developer writes the blueprint of his API using the editor which is in the middle of the screen. The syntax of the blueprint is provided by the specification, which is OpenAPI in this example since we are analyzing the Swagger platform. However, the tools that can be observed at the rest of the screen are provided by the platform, which is Swagger. Swagger renders your blueprint and adds items regarding your design to the interface. Thus, the developer gains much more assistance while designing an API.

![Swagger Export](https://github.com/egirgin/kaggle_competition_trendyol/blob/master/export%20swagger.JPG)         ![Swagger JSON](https://github.com/egirgin/kaggle_competition_trendyol/blob/master/json%20swagger.JPG)

Using the extendable menu from the right top called "Export", the developer may convert his design to an SDK written in a programming language like Python, Java, or NodeJS. This process is called _Swagger-to-Code_. Also, the developer can create a document for his API using export options or dump his API in the JSON format. Those exported types are deployable.

Note: We can refer to another API using `$ref` tag in the OpenAPI. [Link](https://swagger.io/docs/specification/using-ref/)

## How to deploy an API?
//TODO

### References:

1. [API vs RESTfulAPI](https://www.freelancinggig.com/blog/2018/11/02/what-is-the-difference-between-api-and-rest-api/)
2. [MuleSoft Advertisement](https://youtu.be/s7wmiS2mSXY)
3. [Endpoints](https://smartbear.com/learn/performance-monitoring/api-endpoints/)
4. [Requests Library](https://requests.readthedocs.io/en/master/)
5. [Google APIs](https://console.developers.google.com/apis/library)
6. [OpenAPI Swagger Doc](https://swagger.io/specification/)
7. [Swagger and OpenAPI](https://swagger.io/blog/api-strategy/difference-between-swagger-and-openapi/)
8. [API Desc. Lang.](https://api-university.com/blog/what-are-api-description-languages/)
9. [OpenAPI Doc](http://spec.openapis.org/oas/v3.0.3)
10. [API Desc. Lang. Comparison](https://www.slideshare.net/SOA_Software/api-description-languages)
11. [Swagger: Developing API](https://swagger.io/blog/api-development/how-to-build-an-api/)
12. [Getting started with Swagger](https://youtu.be/K4ftoyg31qs)
13. [Rest to AWS](https://youtu.be/kE6EEHr8B4U)