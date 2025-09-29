Great question 👍
Unlike SQL (`AUTO_INCREMENT`), MongoDB does **not** have a built-in auto-increment feature. By default, it uses `_id: ObjectId()` for uniqueness.

But we can **simulate auto-increment** using a separate **counters collection** and the `$inc` operator.

---

## 📌 Step 1: Create a Counters Collection

This will track the sequence for `customers`.

```javascript
db.createCollection("counters");

db.counters.insertOne({
  _id: "customerid",   // sequence name
  seq: 0
});
```

---

## 📌 Step 2: Create a Function to Get Next Sequence

```javascript
function getNextSequence(name) {
  var ret = db.counters.findOneAndUpdate(
    { _id: name },
    { $inc: { seq: 1 } },      // increment sequence
    { returnDocument: "after" } // return updated value (MongoDB 5+)
  );
  return ret.value.seq;
}
```

---

## 📌 Step 3: Insert with Auto-Increment `_id`

```javascript
db.customers.insertOne({
  _id: getNextSequence("customerid"),   // auto-increment ID
  name: "New Customer",
  age: 30,
  address: "Chennai",
  salary: 5000.00
});
```

👉 If the last `_id` was 6, the new one becomes 7 automatically.

---

## 📌 Step 4: Insert Multiple with Auto-Increment

```javascript
db.customers.insertMany([
  {
    _id: getNextSequence("customerid"),
    name: "Anita",
    age: 28,
    address: "Pune",
    salary: 6000
  },
  {
    _id: getNextSequence("customerid"),
    name: "Rajesh",
    age: 35,
    address: "Hyderabad",
    salary: 7500
  }
]);
```

---

✅ Now your `CUSTOMERS` collection has **auto-incrementing IDs** like SQL `AUTO_INCREMENT`.

---

👉 Do you want me to extend your earlier **db.createCollection("customers", options)** example and include this **auto-increment logic** as a default insert pattern?
