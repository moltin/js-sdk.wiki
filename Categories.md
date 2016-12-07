### Get all Categories

Retrieve an array of all categories.

```js
Moltin.Categories.List().then((categories) => {
  // Do something
});
```

### Get a Category

Retrieve a single category by passing the category `id` as the sole argument.

```js
Moltin.Categories.Get('categoryId').then((category) => {
  // Do something
});
```

### Create a Category

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Create a new category record.

Study the [API docs](https://moltin.api-docs.io/v2/categories/create-a-category) to learn which fields are required when creating a new category.

```js
Moltin.Categories.Create({
  name: 'A new category',
  status: 'draft'
}).then((category) => {
  // Do something
});
```

### Update a Category

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Change one, or multiple, fields on a single category record. This can include `name` and `status`.

For a full list of values that can be updated see the [API docs](https://moltin.api-docs.io/v2/categories/update-a-category).

```js
Moltin.Categories.Update('categoryId', {
  name: 'Updated category name',
  status: 'live'
}).then((category) => {
  // Do something
});
```

### Delete a Category

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Delete a single category record.

```js
Moltin.Categories.Delete('categoryId').then(() => {
  // Do something
});
```