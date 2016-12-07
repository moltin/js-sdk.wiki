### Get all Gateways

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Retrieve an array of all available gateways.

```js
Moltin.Gateways.List().then((gateways) => {
  // Do something
});
```

### Get a Gateway

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Retrieve a single gateway by passing the gateway `slug` as the sole argument.

```js
Moltin.Gateways.Get('gatewaySlug').then((gateway) => {
  // Do something
});
```

### Enable/disable a Gateway

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Set whether a gateway can be used as a payment method for your store.

```js
Moltin.Gateways.Enabled('gatewaySlug', false).then((gateway) => {
  // Do something
});
```

### Update a Gateway

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Each gateway has their own settings. Use the `Get` method to retrieve the available settings for that gateway.

```js
Moltin.Gateways.Get('gatewaySlug');
```

Once you know the available fields for the gateway, you can then update them using the method below.

```js
Moltin.Gateways.Update('gatewaySlug', {
  key: value
}).then((gateway) => {
  // Do something
});
```