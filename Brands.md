## Get all

Returns an array of all available brands.

```js
return Moltin.Brands.All()
.then((brands) => {
  // 200 response
  console.log(brands);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

### Limiting and offsetting

Use `Limit()` to determine the number of brands returned.

```js
return Moltin.Brands.Limit(10).All()
.then((brands) => {
  // 200 response
  console.log(brands);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

Offset your results for pagination.

```js
return Moltin.Brands.Limit(10).Offset(10).All()
.then((brands) => {
  // 200 response
  console.log(brands);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

### Sorting

Use `Sort()` to for an array of sorted brands. Prefix your value with a `-` to reverse the order.

```js
return Moltin.Brands.Sort('name').All()
.then((brands) => {
  // 200 response
  console.log(brands);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});

// OR

return Moltin.Brands.Sort('-name').All()
.then((brands) => {
  // 200 response
  console.log(brands);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

### Includes

To include other data in your request (such as products), use the `With()` method.

```js
return Moltin.Brands.With('products').All()
.then((brands) => {
  // 200 response
  console.log(brands);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

## Get a single resource

Retrieve a single brand by passing an `id` as the sole argument.

```js
return Moltin.Brands.Get(brandId)
.then((brand) => {
  // 200 response
  console.log(brand);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

### Includes

To include other data in your request (such as products), use the `With()` method.

```js
return Moltin.Brands.With('products').Get(brandId)
.then((brand) => {
  // 200 response
  console.log(brand);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

## Create

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Create a new brand.

Study the [API docs](https://moltin.api-docs.io/v2/brands/create-a-brand) to learn which fields are required when creating a new brand.

```js
Moltin.Brands.Create({
  name: 'A new brand',
  status: 'draft'
}).then((brand) => {
  // 201 response
  console.log(brand);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

## Update

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Change one, or multiple, fields on a brand. This can include `name` and `status`.

For a full list of values that can be updated see the [API docs](https://moltin.api-docs.io/v2/brands/update-a-brand).

```js
Moltin.Brands.Update(brandId, {
  name: 'Updated brand name',
  status: 'live'
}).then((brand) => {
  // 200 response
  console.log(brand);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```

## Delete

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Delete a brand.

```js
Moltin.Brands.Delete(brandId)
.then((brand) => {
  // 200 response
  console.log(brand);
})
.catch((error) => {
  // 4xx, 5xx response
  console.log(error);
});
```