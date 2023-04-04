This is the technical portfolio sample of Angela

# Stripe Documentation
## Introduction
 ->  what is Stripe? ;What is the API all about? ; Use this API for Financial services
## How to Connect to the Stripe API
To connect to the Stripe API you need to use Stripe https://api.stripe.com base URL
You also need to register on Stripe.com to get full access

## How to Authenticate to the Stripe API
go to Stripe and get the secret key bearer token and then...

Stripe support the following API authentication 
bearer token example
"Authorization: Bearer sk_test_51Mt74OIqeGKlWtPpQHM9R6wtvnRgVVcWWFdPhhvp3TPx65Lfsc8kt179CV8ybe7AdpfAQOvmoC4y3cN985a938L400E4Y6YcLb" 

## type of requests and responses
what can you use 
what can you expect

## Functionality
what you can do with this API
As a developer you can use the Stripe API to check a balance on a credit card
GET option is only possible for this request. The endpoint is 
`{{baseUrl}}/v1/balance `
 
and responses

#### Code `200 OK`

Inside the response is the following

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "aud",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "aud",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

### Parameters
Parameter1 
