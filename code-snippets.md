# n8n Code Node Snippet Library

## 1. Filter Invalid Emails

```javascript
const emails = [
  "akshaya@gmail.com",
  "invalid-email",
  "ravi@gmail.com",
  ""
];

const validEmails = emails.filter(
  email => email && email.includes("@")
);

return validEmails.map(email => ({
  json: { email }
}));
```

**Concept:** `filter()` keeps items that satisfy a condition.

## 2. Group Records by Country

```javascript
const customers = [
  { name: "Akshaya", country: "India" },
  { name: "Ravi", country: "USA" },
  { name: "Priya", country: "India" }
];

const grouped = customers.reduce((result, customer) => {
  const country = customer.country;

  if (!result[country]) {
    result[country] = [];
  }

  result[country].push(customer.name);
  return result;
}, {});

return [{ json: grouped }];
```

**Concept:** `reduce()` builds a grouped result.

## 3. Calculate Total Sales

```javascript
const sales = [
  { product: "Laptop", price: 50000 },
  { product: "Mouse", price: 1000 },
  { product: "Keyboard", price: 2000 },
  { product: "Monitor", price: 15000 }
];

const total = sales.reduce((sum, item) => {
  return sum + item.price;
}, 0);

return [{
  json: {
    totalSales: total
  }
}];
```

**Expected total:** 68000

**Concept:** `reduce()` adds values to calculate a total.

---

## JavaScript Concepts Learned

- `const# n8n Code Node Snippet Library

## 1. Filter Invalid Emails

```javascript
const emails = [
  "akshaya@gmail.com",
  "invalid-email",
  "ravi@gmail.com",
  ""
];

const validEmails = emails.filter(
  email => email && email.includes("@")
);

return validEmails.map(email => ({
  json: { email }
}));
```

**Concept:** `filter()` keeps items that satisfy a condition.

## 2. Group Records by Country

```javascript
const customers = [
  { name: "Akshaya", country: "India" },
  { name: "Ravi", country: "USA" },
  { name: "Priya", country: "India" }
];

const grouped = customers.reduce((result, customer) => {
  const country = customer.country;

  if (!result[country]) {
    result[country] = [];
  }

  result[country].push(customer.name);
  return result;
}, {});

return [{ json: grouped }];
```

**Concept:** `reduce()` builds a grouped result.

## 3. Calculate Total Sales

```javascript
const sales = [
  { product: "Laptop", price: 50000 },
  { product: "Mouse", price: 1000 },
  { product: "Keyboard", price: 2000 },
  { product: "Monitor", price: 15000 }
];

const total = sales.reduce((sum, item) => {
  return sum + item.price;
}, 0);

return [{
  json: {
    totalSales: total
  }
}];
```

**Expected total:** 68000

**Concept:** `reduce()` adds values to calculate a total.

---

## JavaScript Concepts Learned

- `const` — declares a variable.
- `Arrays`— store multiple values.
- `filter()` — selects items.
- `map()` — transforms items.
- `reduce()` — combines items into one result.
- `return` — sends output from the Code node. — declares a variable.
- Arrays — store multiple values.
- `filter()` — selects items.
- `map()` — transforms items.
- `reduce()` — combines items into one result.
- `return` — sends output from the Code node.
