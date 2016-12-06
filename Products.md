# Products

## Get all Products

```js
Moltin.Products.List().then((products) => {
  // Do something
});
```

## Get a Product

You can retrieve information for a single product by using the `Get` method and passing the product ID as the sole argument.

```js
Moltin.Products.Get('id').then((product) => {
  // Do something
});
```