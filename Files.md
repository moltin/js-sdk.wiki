### Get all Files

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Retrieve an array of all files.

```js
Moltin.Files.List().then((files) => {
  // Do something
});
```

### Get a File

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Retrieve a single file by passing the file `id` as the sole argument.

```js
Moltin.Files.Get('fileId').then((file) => {
  // Do something
});
```

### Create a File

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Create a new file.

Study the [API docs](https://moltin.api-docs.io/v2/files/create-a-file) to learn which fields are required when creating a new file.

```js
Moltin.Files.Create({
  file: '',
  public: true
}).then((file) => {
  // Do something
});
```

### Delete a File

> This functionality is limited by access token scope. See [Authentication](https://github.com/moltin/js-sdk/wiki/Authentication) for more information.

Delete a single file.

```js
Moltin.File.Delete('fileId').then(() => {
  // Do something
});
```
