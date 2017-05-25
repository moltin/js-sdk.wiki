### Get a Cart

Retrieve details of the current cart.
```js
Moltin.Cart.Get().then((cart) => {
  // Do something
});
```

### Get all Cart items

Retrieve an array of all items in the current cart.

```js
Moltin.Cart.Items().then((cart) => {
  // Do something
});
```

### Add a Product to a Cart

Add a single product to a cart by passing the product `id` as the sole argument.

```js
Moltin.Cart.AddProduct('productId').then((cart) => {
  // Do something
});
```

Optionally add a quantity argument to add multiple of the same product. If no quantity argument is passed, a value of `1` will be used.

```js
Moltin.Cart.AddProduct('productId', 4).then((cart) => {
  // Do something
});
```

### Remove an item from a Cart

Remove a single item from a cart by passing the item `id` as the sole argument.

> The required `id` is the identifier for the item in the cart, rather than the product.

```js
Moltin.Cart.RemoveItem('itemId').then((cart) => {
  // Do something
});
```

### Update the quantity of a Cart item

Update the quantity of a cart item by passing the item `id` and desired quantity as the arguments.

> The required `id` is the identifier for the item in the cart, rather than the product.

```js
Moltin.Cart.UpdateItemQuantity('itemId', 3).then((cart) => {
  // Do something
});
```

### Checkout a Cart

Checkout a cart and create an incomplete order. This does **not** delete the cart.

Study the [API docs](https://moltin.api-docs.io/v2/checkout-and-orders/checkout) to learn which fields are required when checking out a cart.

```js
Moltin.Cart.Checkout({
  customer: {
    name: 'John Doe',
    email: 'john@doe.co'
  },
  shipping_address: {
    first_name: 'John',
    last_name: 'Doe',
    line_1: '2nd Floor British India House',
    line_2: '15 Carliol Square',
    city: 'Newcastle Upon Tyne',
    postcode: 'NE1 6UF',
    county: 'Tyne & Wear',
    country: 'United Kingdom'
  },
  billing_address: {
    first_name: 'John',
    last_name: 'Doe',
    line_1: '2nd Floor British India House',
    line_2: '15 Carliol Square',
    city: 'Newcastle Upon Tyne',
    postcode: 'NE1 6UF',
    county: 'Tyne & Wear',
    country: 'United Kingdom'
  }
}).then((order) => {
  // Do something
});
```

### Delete a Cart

Delete a cart and all associated cart items.

```js
Moltin.Cart.Delete().then(() => {
  // Do something
});
```