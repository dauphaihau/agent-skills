# Result Examples

Examples of code before and after `readability-refactor` edits.

## Example 1: Meaningful Variable Names

### Before

```js
let x = getUser();
let y = x.age;
let z = y > 18;
```

### After

```js
const user = getUser();
const userAge = user.age;
const isAdult = userAge > 18;
```

## Example 2: Meaningful Function Names

### Before

```js
function doStuff(data) {
  return data.filter((x) => x.active);
}
```

### After

```js
function getActiveUsers(users) {
  return users.filter((user) => user.active);
}
```

## Example 3: Boolean Naming

### Before

```js
const active = user.status === "active";
const permission = role === "admin";
```

### After

```js
const isActive = user.status === "active";
const hasAdminPermission = role === "admin";
```

## Example 4: Collection Naming

### Before

```js
const item = fetchUsers();
const thing = products.filter((p) => p.inStock);
```

### After

```js
const users = fetchUsers();
const inStockProducts = products.filter((product) => product.inStock);
```

## Example 5: Collective Names That Stay Clear

### Before

```js
const userList = response.data;
const imageItems = mediaLibrary.media;
const historyItems = session.history;
```

### After

```js
const userData = response.data;
const media = mediaLibrary.media;
const history = session.history;
```
