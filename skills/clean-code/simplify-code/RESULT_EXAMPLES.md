# Result Examples

Examples of code before and after `simplify-code` edits.

## Example 1: Reduce Nested Conditionals

### Before

```js
function getDiscount(user) {
  if (user) {
    if (user.isActive) {
      if (user.hasCoupon) {
        return 20;
      }
    }
  }

  return 0;
}
```

### After

```js
function getDiscount(user) {
  if (!user || !user.isActive || !user.hasCoupon) {
    return 0;
  }

  return 20;
}
```

## Example 2: Remove Unnecessary Temporary Variables

### Before

```js
function isEligible(user) {
  const isLoggedIn = user !== null;
  const hasPermission = user && user.role === "admin";
  const result = isLoggedIn && hasPermission;

  return result;
}
```

### After

```js
function isEligible(user) {
  return user !== null && user.role === "admin";
}
```

## Example 3: Remove Unneeded Abstraction

### Before

```js
function createActiveFilter() {
  return function filterActiveUser(user) {
    return user.active;
  };
}

const activeUsers = users.filter(createActiveFilter());
```

### After

```js
const activeUsers = users.filter((user) => user.active);
```

## Example 4: Drop Unused Flexibility

### Before

```js
function formatPrice(price, options = {}) {
  const symbol = options.symbol || "$";
  const decimals = options.decimals ?? 2;
  const showSymbol = options.showSymbol !== false;

  if (!showSymbol) {
    return price.toFixed(decimals);
  }

  return `${symbol}${price.toFixed(decimals)}`;
}
```

### After

```js
function formatPrice(price) {
  return `$${price.toFixed(2)}`;
}
```

## Example 5: Keep Dominant Flow Obvious

### Before

```js
function saveUser(user) {
  if (!user) {
    return;
  }

  const payload = buildUserPayload(user);
  const request = createSaveRequest(payload);
  const response = sendRequest(request);

  return response;
}
```

### After

```js
function saveUser(user) {
  if (!user) {
    return;
  }

  return sendRequest(createSaveRequest(buildUserPayload(user)));
}
```
