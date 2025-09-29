Perfect 👍 Since you are a **beginner**, here’s a **simple, step-by-step 10-Day MongoDB Syllabus**.
Each day has **topics + what you will practice with examples**.

---

# 📘 10-Day MongoDB Beginner Syllabus

---

### **Day 1: Introduction & Installation**

* What is MongoDB (NoSQL vs SQL)
* Install MongoDB & MongoDB Compass
* Start MongoDB server
* Create your first database & collection

**Example:**

```js
use mydb
db.createCollection("students")
```

---

### **Day 2: Insert Documents**

* `insertOne()` → insert a single document
* `insertMany()` → insert multiple documents
* Understand JSON structure in MongoDB

**Example:**

```js
db.students.insertOne({ name: "Alice", age: 22, city: "Delhi" })
db.students.insertMany([
  { name: "Bob", age: 23, city: "Mumbai" },
  { name: "Charlie", age: 21, city: "Pune" }
])
```

---

### **Day 3: Find Documents**

* `find()` to fetch data
* Filters & conditions
* Projection → select specific fields

**Example:**

```js
db.students.find({ age: 22 })
db.students.find({}, { name: 1, city: 1, _id: 0 })
```

---

### **Day 4: Update Documents**

* `updateOne()`
* `updateMany()`
* Operators: `$set`, `$inc`, `$rename`

**Example:**

```js
db.students.updateOne({ name: "Alice" }, { $set: { city: "Kolkata" } })
db.students.updateMany({}, { $inc: { age: 1 } })
```

---

### **Day 5: Delete Documents**

* `deleteOne()`
* `deleteMany()`

**Example:**

```js
db.students.deleteOne({ name: "Charlie" })
db.students.deleteMany({ city: "Delhi" })
```

---

### **Day 6: Query Operators**

* Comparison: `$eq`, `$ne`, `$gt`, `$lt`, `$in`, `$nin`
* Logical: `$and`, `$or`, `$not`, `$nor`

**Example:**

```js
db.students.find({ age: { $gt: 22 } })
db.students.find({ $or: [ { city: "Mumbai" }, { age: { $lt: 22 } } ] })
```

---

### **Day 7: Sorting & Indexing**

* `sort()`
* `limit()`
* Create and use indexes for performance

**Example:**

```js
db.students.find().sort({ age: -1 }).limit(3)
db.students.createIndex({ name: 1 })
```

---

### **Day 8: Aggregation Framework**

* `$match`, `$group`, `$sort`, `$project`
* Basic data analysis using aggregation

**Example:**

```js
db.students.aggregate([
  { $match: { city: "Mumbai" } },
  { $group: { _id: "$city", avgAge: { $avg: "$age" } } }
])
```

---

### **Day 9: Arrays & Nested Documents**

* `$push`, `$addToSet`
* `$elemMatch`
* `$size` to check array length

**Example:**

```js
db.students.updateOne({ name: "Alice" }, { $push: { hobbies: "reading" } })
db.students.find({ hobbies: { $elemMatch: { $eq: "reading" } } })
```

---

### **Day 10: Connecting MongoDB with Python**

* Install `pymongo`
* Connect to MongoDB
* Insert & find documents with Python

**Python Example:**

```python
from pymongo import MongoClient

client = MongoClient("mongodb://localhost:27017/")
db = client["mydb"]
col = db["students"]

col.insert_one({"name": "Ravi", "age": 24, "city": "Hyderabad"})
for x in col.find():
    print(x)
```

---

✅ By the end of 10 days, you’ll know all **MongoDB basics** and how to use it with Python.

Would you like me to prepare a **PDF version of this syllabus** for you (like a small study guide you can keep)?
