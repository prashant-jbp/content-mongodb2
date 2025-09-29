
Got it 👍
Let’s use the **customers** collection we converted from SQL → MongoDB.

---

## 1. View All Documents (Like `SELECT * FROM CUSTOMERS;`)

```javascript
db.customers.find();
```

---

## 2. Update Commands

### Update One Field

(Update salary of customer with `_id: 1` → Ramesh)

```javascript
db.customers.updateOne(
  { _id: 1 },                 // filter (WHERE condition)
  { $set: { salary: 3000 } }  // update action
);
```

### Update Multiple Fields

(Update Ramesh’s age and salary together)

```javascript
db.customers.updateOne(
  { _id: 1 },
  { $set: { age: 33, salary: 3500 } }
);
```

### Update Many

(Increase salary of all customers in **Delhi** by 500)

```javascript
db.customers.updateMany(
  { address: "Delhi" },
  { $inc: { salary: 500 } }  // $inc increases value
);
```

---

## 3. Delete Commands

### Delete One

(Delete customer with `_id: 6` → Komal)

```javascript
db.customers.deleteOne({ _id: 6 });
```

### Delete Many

(Delete all customers with salary < 2000)

```javascript
db.customers.deleteMany({ salary: { $lt: 2000 } });
```

### Delete All Documents (Like `TRUNCATE TABLE`)

```javascript
db.customers.deleteMany({});
```

---

## 4. Extra Examples (Bonus)

* **Rename a field** (rename `address` → `city`)

```javascript
db.customers.updateMany(
  {},
  { $rename: { "address": "city" } }
);
```

* **Unset (remove) a field** (remove salary field for `_id: 2`)

```javascript
db.customers.updateOne(
  { _id: 2 },
  { $unset: { salary: "" } }
);
```

---

👉 Do you want me to also give you the **equivalent SQL commands** for these MongoDB updates/deletes, so you can directly compare side by side?
