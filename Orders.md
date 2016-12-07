### Paying for an Order

Complete a payment for an existing order.

For a list of all available gateways and their expected request payloads see the [API docs](https://moltin.api-docs.io/v2/paying-for-an-order).

```js
// Pay using Braintree Payment Method Token
Moltin.Orders.Payment('orderId', {
  gateway: 'braintree',
  payment_method_token: XXX
}).then(() => {
  // Do something
});
```

### Get all Orders

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Retrieve an array of all orders.

```js
Moltin.Orders.List().then((orders) => {
  // Do something
});
```

### Get an Order

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Retrieve a single order by passing the order `id` as the sole argument.

```js
Moltin.Orders.Get('orderId').then((order) => {
  // Do something
});
```