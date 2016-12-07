### Get all Brands

Retrieve an array of all brands.

```js
Moltin.Brands.List().then((brands) => {
  // Do something
});
```

### Get a Brand

Retrieve a single brand by passing the brand ID as the sole argument.

```js
Moltin.Brands.Get('brandId').then((brand) => {
  // Do something
});
```

### Create a Brand

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Create a new brand record.

Study the [API docs](https://moltin.api-docs.io/v2/brands/create-a-brand) to learn which fields are required when creating a new brand.

```js
Moltin.Brands.Create({
  name: 'A new brand',
  status: 'draft'
}).then((brand) => {
  // Do something
});
```

### Update a Brand

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Change one, or multiple, fields on a single brand record. This can include `name` and `status`.

For a full list of values that can be updated see the [API docs](https://moltin.api-docs.io/v2/brands/update-a-brand).

```js
Moltin.Brands.Update('brandId', {
  name: 'Updated brand name',
  status: 'live'
}).then((product) => {
  // Do something
});
```

### Delete a Brand

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Delete a single brand record.

```js
Moltin.Brands.Delete('brandId').then(() => {
  // Do something
});
```