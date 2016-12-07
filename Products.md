## Base

### Get all Products

Retrieve an array of all products.

```js
Moltin.Products.List().then((products) => {
  // Do something
});
```

### Get a Product

Retrieve a single product by passing the product `id` as the sole argument.

```js
Moltin.Products.Get('productId').then((product) => {
  // Do something
});
```

### Create a Product

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Create a new product record.

Study the [API docs](https://moltin.api-docs.io/v2/products/create-a-new-product) to learn which fields are required when creating a new product.

```js
Moltin.Products.Create({
  name: 'A new product',
  slug: 'a-new-product',
  sku: '00001',
  manage_stock: true,
  description: 'A fantastic, new product available today!',
  price: [{
    amount: 100,
    currency: 'USD',
    includex_tax: false
  }],
  status: 'live'
}).then((product) => {
  // Do something
});
```

### Update a Product

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Change one, or multiple, fields on a single product record. This can include `name`, `description` and `status`.

For a full list of values that can be updated see the [API docs](https://moltin.api-docs.io/v2/products/update-a-product).

```js
Moltin.Products.Update('productId', {
  name: 'Updated product name',
  status: 'draft'
}).then((product) => {
  // Do something
});
```

### Delete a Product

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Delete a single product record.

```js
Moltin.Products.Delete('productId').then(() => {
  // Do something
});
```

## Relationships

### Add a Relationship

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Create a new relationship between a product and another resource.

```js
Moltin.Products.AddRelationship('productId', {
  type: 'brand', // 'brand', 'category', 'collection', 'file'
  id: 'brandId'
}).then(() => {
  // Do something
});
```

### Delete a Relationship

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Delete an existing relationship between a product and another resource.

```js
Moltin.Products.DeleteRelationship('productId', {
  type: 'category', // 'brand', 'category', 'collection', 'file'
  id: 'categoryId'
}).then(() => {
  // Do something
});
```