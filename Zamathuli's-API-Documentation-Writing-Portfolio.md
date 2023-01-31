This is the software technical writing portfolio of Zama Matseke.

# Sample Stripe API Documentation

## Introduction
-> what is Stripe, and what type of API does Stripe use? Who uses this API .. finance management of online  
stores...

## How to connect to the Stripe API
![Stripe landing page](https://github.com/ZamaZoe/User-Assistant-Developer/blob/main/1.png)
-> what is the stripe base URL
.... to connect to the Stripe API, you must use this link [https://api.stripe.com](Stripe base URL)
.... You also need to register for an account on Stripe .com to get full access .....


## How to authenticate to the Stripe API
...you need to obtain the API key
...Steps to get the API key
...the types of authentication supported by Stripe API
- bearer token, explain and give an example of how it looks like
- OAuth
- normal authentication

![authentication1](https://user-images.githubusercontent.com/105212105/215740834-5440ab86-04e2-48b1-ae00-cf7a367f8272.png)

If you need to authenticate via bearer auth (e.g., for a cross-origin request), use -H "Authorization: Bearer `**sk_test_51MW2PiGfIIv3cJxutyBMxrZbqziBf8piqrEjY6GjqQBMOQXlL1cfou8ZREWSUQEfCCXqHKbWO43ftEDTkhEroncg00BlgKcaUH"**` instead of -u `**sk_test_51MW2PiGfIIv3cJxutyBMxrZbqziBf8piqrEjY6GjqQBMOQXlL1cfou8ZREWSUQEfCCXqHKbWO43ftEDTkhEroncg00BlgKcaUH**`.

## Requests and responses of the Stripe API           

`GET : {{baseUrl}}/v1/balance`


                                                         


what are the requests you can make
what can you expect as a response

## Functionality
What can you do with this particular API, or what can one do using the Stipe API?
As a developer, you can use the Stripe API for the following functions listed below: 
- Check balance, check the balance on the credit card. 
- create charges
- create customers
- create different events
You can summarize all these functionalities.
This API allows you to check the balance of the credit card that is being charged.  

### This exercise aims to take one functionality and explain it in detail. 

### Balance
You can use the balance request to find out what's the amount available on the credit card.
- You can perform a get operation
- this is the only operation you can perform for this request. 
- End-point for this operation :`{{baseUrl}}/v1/balance`

`GET` operation 
End-point - 

### Responses

The response will return the standard code 
Response code `200: OK`

`{
  "object": "balance",
  "available": [
    {
      "amount": 0,
      "currency": "usd",
      "source_types": {
        "card": 0
      }
    }
  ],
  "livemode": false,
  "pending": [
    {
      "amount": 0,
      "currency": "usd",
      "source_types": {
        "card": 0
      }
    }
  ]
}`

### Parameters: document what the developers have given in value pairs etc. 
parameter 1: this is when you should use
it is a string and integer
it's optional
it mandatory
prefixed values 
given example

Test this parameter and see if it is working 
send the request to see if it dies precisely what you will be documenting.

Document all types of responses to expect, such as bad request, unprocessable entity, not found, internal error, module not found...

## Documentation of an API

- test it and then document
-if it fails, you go back to the developer and work it out together until it works, then you can document it. 


