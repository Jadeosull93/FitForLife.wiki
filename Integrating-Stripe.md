# Integrating Stripe into Django
Stripe works with what are called payment intents. The process will be that when a user hits the checkout page the checkout view will call out to stripe and create a payment intent for the current amount of the shopping bag. When stripe creates it. it'll also have a secret that identifies it. Which will be returned to us and we'll send it to the template as the client secret variable. Then in the JavaScript on the client side.<br/>
We'll call the confirm card payment method from stripe js.
Using the client secret which will verify the card number.
## Testing
And enter the stripe test card number. 424242424242, You can use any CVC, any date in the future for the expiration date. And any five-digit postal code.<br/>

* [Test Site](https://dashboard.stripe.com/test/developers)
* [Stripe Documentation](https://stripe.com/docs/payments/accept-a-payment?integration=elements)

## Creating a Web Hook Endpoint
* Add a new endpoint with the URL of your site: https://8000-b..25............5.ws-eu01.gitpod.io/**checkout/wh**
* Register to receive all events and add the endpoint.
* This will take us to a page where we can reveal the web hook secret key. Add this to your: https://gitpod.io/settings/
* You can send a test event from this page: https://dashboard.stripe.com/test/webhooks/
* We can review logs here: https://dashboard.stripe.com/test/logs/

## Testing a Web Hook Endpoint using CLI
* [Stripe Documentation](https://stripe.com/docs/webhooks/test)

## Webhook Problems
2020-11-27T20:05:08.604987+00:00 app[web.1]: 2020-11-27 20:05:08,604 django       WARNING  Webhook:Invalid signature <br/>
2020-11-27T20:05:08.605233+00:00 app[web.1]: 2020-11-27 20:05:08,605 django.request WARNING  Bad Request: /checkout/wh/ <br/>
2020-11-27T20:05:08.605664+00:00 app[web.1]: 10.32.205.200 - - [27/Nov/2020:20:05:08 +0000] "POST /checkout/wh/ HTTP/1.1" 400 63 "-"  "Stripe/1.0 

2020-11-27T20:05:08.609348+00:00 heroku[router]: at=info method=POST path="/checkout/wh/" host=django-ffl-app.herokuapp.com request_id=479c689a-76da-4e7e-8e29-f3bb4c80a997 fwd="54.187.216.72" dyno=web.1 connect=1ms service=5ms status=400 bytes=318 protocol=https
2020-11-27T20:05:08.604570+00:00 app[web.1]: 2020-11-27 20:05:08,604 django       WARNING  Webhook called
2020-11-27T20:05:08.604780+00:00 app[web.1]: 2020-11-27 20:05:08,604 django       WARNING  Webhook: creating event
2020-11-27T20:05:08.604987+00:00 app[web.1]: 2020-11-27 20:05:08,604 django       WARNING  Webhook:Invalid signature
2020-11-27T20:05:08.605233+00:00 app[web.1]: 2020-11-27 20:05:08,605 django.request WARNING  Bad Request: /checkout/wh/
2020-11-27T20:05:08.605664+00:00 app[web.1]: 10.32.205.200 - - [27/Nov/2020:20:05:08 +0000] "POST /checkout/wh/ HTTP/1.1" 400 63 "-" "Stripe/1.0 