There are two types of authentication permitted from the JavaScript SDK.

```js
const Moltin = moltin.gateway({
  client_id: 'XXX'
});
```

```js
// Will return an `access_token`
Moltin.Authenticate().then((response) => {
  console.log
});
```

||Implicit|Client credentials|
|--------|--------|------------------|
|[Products](https://github.com/moltin/js-sdk/wiki/Products)|✅ Read 🚫 Write|✅ Read ✅ Write|
|[Brands](https://github.com/moltin/js-sdk/wiki/Brands)|✅ Read 🚫 Write|✅ Read ✅ Write|
|[Categories](https://github.com/moltin/js-sdk/wiki/Categories)|✅ Read 🚫 Write|✅ Read ✅ Write|
|[Collections](https://github.com/moltin/js-sdk/wiki/Collections)|✅ Read 🚫 Write|✅ Read ✅ Write|
|[Files](https://github.com/moltin/js-sdk/wiki/Files)|✅ Read 🚫 Write|✅ Read ✅ Write|
|[Cart](https://github.com/moltin/js-sdk/wiki/Cart)|✅ Read ✅ Write|✅ Read ✅ Write|
|[Orders](https://github.com/moltin/js-sdk/wiki/Orders)|🚫 Read ✅ Write|✅ Read ✅ Write|
|[Gateways](https://github.com/moltin/js-sdk/wiki/Gateways)|🚫 Read 🚫 Write|✅ Read ✅ Write|