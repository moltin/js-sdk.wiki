### Get all Collections

Retrieve an array of all collections.

```js
Moltin.Collections.List().then((collections) => {
  // Do something
});
```

### Get a Collection

Retrieve a single collection by passing the collection `id` as the sole argument.

```js
Moltin.Collections.Get('collectionId').then((collection) => {
  // Do something
});
```

### Create a Collection

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Create a new collection record.

Study the [API docs](https://moltin.api-docs.io/v2/collections/create-a-collection) to learn which fields are required when creating a new collection.

```js
Moltin.Collections.Create({
  name: 'A new collection',
  status: 'draft'
}).then((collection) => {
  // Do something
});
```

### Update a Collection

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Change one, or multiple, fields on a single collection record. This can include `name` and `status`.

For a full list of values that can be updated see the [API docs](https://moltin.api-docs.io/v2/collections/update-a-collection).

```js
Moltin.Collections.Update('collectionId', {
  name: 'Updated collection name',
  status: 'live'
}).then((collection) => {
  // Do something
});
```

### Delete a Collection

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Delete a single collection record.

```js
Moltin.Collections.Delete('collectionId').then(() => {
  // Do something
});
```