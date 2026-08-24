# Result Examples

Examples of code before and after `reduce-duplication` edits.

## Example 1: Repeated Validation Logic

### Before

```js
function createUser(user) {
  if (!user.email) {
    throw new Error("Email is required");
  }

  if (!user.name) {
    throw new Error("Name is required");
  }

  return saveUser(user);
}

function updateUser(user) {
  if (!user.email) {
    throw new Error("Email is required");
  }

  if (!user.name) {
    throw new Error("Name is required");
  }

  return persistUser(user);
}
```

### After

```js
function validateUser(user) {
  if (!user.email) {
    throw new Error("Email is required");
  }

  if (!user.name) {
    throw new Error("Name is required");
  }
}

function createUser(user) {
  validateUser(user);
  return saveUser(user);
}

function updateUser(user) {
  validateUser(user);
  return persistUser(user);
}
```

## Example 2: Repeated Mapping Structure

### Before

```js
const userOptions = users.map((user) => ({
  label: user.name,
  value: user.id,
}));

const teamOptions = teams.map((team) => ({
  label: team.name,
  value: team.id,
}));
```

### After

```js
function toOptions(items) {
  return items.map((item) => ({
    label: item.name,
    value: item.id,
  }));
}

const userOptions = toOptions(users);
const teamOptions = toOptions(teams);
```

## Example 3: Repeated Knowledge

### Before

```js
function canEdit(user) {
  return user.role === "admin" || user.role === "editor";
}

function canPublish(user) {
  return user.role === "admin" || user.role === "editor";
}
```

### After

```js
function canManageContent(user) {
  return user.role === "admin" || user.role === "editor";
}

function canEdit(user) {
  return canManageContent(user);
}

function canPublish(user) {
  return canManageContent(user);
}
```

## Example 4: Shared Request Setup

### Before

```js
function fetchUsers() {
  return fetch("/api/users", {
    method: "GET",
    headers: {
      Authorization: `Bearer ${token}`,
      "Content-Type": "application/json",
    },
  });
}

function fetchProducts() {
  return fetch("/api/products", {
    method: "GET",
    headers: {
      Authorization: `Bearer ${token}`,
      "Content-Type": "application/json",
    },
  });
}
```

### After

```js
function createJsonGetOptions(token) {
  return {
    method: "GET",
    headers: {
      Authorization: `Bearer ${token}`,
      "Content-Type": "application/json",
    },
  };
}

function fetchUsers() {
  return fetch("/api/users", createJsonGetOptions(token));
}

function fetchProducts() {
  return fetch("/api/products", createJsonGetOptions(token));
}
```

## Example 5: Keep Differences Explicit

### Before

```js
function sendWelcomeEmail(user) {
  return sendEmail({
    to: user.email,
    subject: "Welcome",
    template: "welcome",
  });
}

function sendPasswordResetEmail(user) {
  return sendEmail({
    to: user.email,
    subject: "Reset your password",
    template: "password-reset",
  });
}
```

### After

```js
function sendUserEmail(user, subject, template) {
  return sendEmail({
    to: user.email,
    subject,
    template,
  });
}

function sendWelcomeEmail(user) {
  return sendUserEmail(user, "Welcome", "welcome");
}

function sendPasswordResetEmail(user) {
  return sendUserEmail(user, "Reset your password", "password-reset");
}
```
