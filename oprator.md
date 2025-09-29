Perfect 👍 You want a **full guide of MongoDB operators** with **examples and comments**.
Let’s break it into main categories:

---

# 🟢 MongoDB Operators with Examples

We’ll assume we’re working on a **`students` collection** with sample data:

```js
db.students.insertMany([
  { name: "Alice", age: 22, course: "Math", marks: 85, city: "Delhi" },
  { name: "Bob", age: 24, course: "Science", marks: 75, city: "Mumbai" },
  { name: "Charlie", age: 21, course: "History", marks: 65, city: "Delhi" },
  { name: "David", age: 27, course: "Math", marks: 90, city: "Kolkata" }
])
```

---

## 1️⃣ **Comparison Operators**

| Operator | Meaning               | Example                                                                 |
| -------- | --------------------- | ----------------------------------------------------------------------- |
| `$eq`    | Equal to              | `db.students.find({ age: { $eq: 22 } })` → Finds students with age = 22 |
| `$ne`    | Not equal             | `db.students.find({ city: { $ne: "Delhi" } })`                          |
| `$gt`    | Greater than          | `db.students.find({ marks: { $gt: 80 } })`                              |
| `$gte`   | Greater than or equal | `db.students.find({ age: { $gte: 24 } })`                               |
| `$lt`    | Less than             | `db.students.find({ marks: { $lt: 70 } })`                              |
| `$lte`   | Less than or equal    | `db.students.find({ marks: { $lte: 75 } })`                             |
| `$in`    | Matches any in list   | `db.students.find({ course: { $in: ["Math", "Science"] } })`            |
| `$nin`   | Not in list           | `db.students.find({ course: { $nin: ["History"] } })`                   |

---

## 2️⃣ **Logical Operators**

| Operator | Meaning                        | Example                                                                   |
| -------- | ------------------------------ | ------------------------------------------------------------------------- |
| `$and`   | All conditions must match      | `db.students.find({ $and: [ { age: { $gt: 20 } }, { city: "Delhi" } ] })` |
| `$or`    | At least one condition matches | `db.students.find({ $or: [ { age: 22 }, { marks: { $gt: 85 } } ] })`      |
| `$not`   | Negates a condition            | `db.students.find({ age: { $not: { $gt: 25 } } })` (age NOT > 25)         |
| `$nor`   | None of the conditions         | `db.students.find({ $nor: [ { city: "Delhi" }, { age: { $lt: 23 } } ] })` |

---

## 3️⃣ **Element Operators**

| Operator  | Meaning                | Example                                          |
| --------- | ---------------------- | ------------------------------------------------ |
| `$exists` | Checks if field exists | `db.students.find({ marks: { $exists: true } })` |
| `$type`   | Matches field type     | `db.students.find({ age: { $type: "int" } })`    |

---

## 4️⃣ **Evaluation Operators**

| Operator | Meaning                     | Example                                                                                                           |
| -------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `$regex` | Pattern match               | `db.students.find({ name: { $regex: "^A" } })` → names starting with A                                            |
| `$expr`  | Use aggregation expressions | `db.students.find({ $expr: { $gt: ["$marks", 80] } })`                                                            |
| `$mod`   | Modulo condition            | `db.students.find({ age: { $mod: [2, 0] } })` → even ages                                                         |
| `$text`  | Full-text search            | After index: `db.students.createIndex({ name: "text" })` then `db.students.find({ $text: { $search: "Alice" } })` |

---

## 5️⃣ **Array Operators**

Let’s add an array field:

```js
db.students.updateOne({ name: "Alice" }, { $set: { hobbies: ["reading", "music"] } })
```

| Operator     | Meaning                  | Example                                                           |
| ------------ | ------------------------ | ----------------------------------------------------------------- |
| `$all`       | Matches all values       | `db.students.find({ hobbies: { $all: ["reading", "music"] } })`   |
| `$size`      | Matches array length     | `db.students.find({ hobbies: { $size: 2 } })`                     |
| `$elemMatch` | Matches element in array | `db.students.find({ hobbies: { $elemMatch: { $eq: "music" } } })` |

---

## 6️⃣ **Update Operators**

| Operator       | Meaning                        | Example                                                                              |
| -------------- | ------------------------------ | ------------------------------------------------------------------------------------ |
| `$set`         | Set field value                | `db.students.updateOne({ name: "Bob" }, { $set: { city: "Pune" } })`                 |
| `$unset`       | Remove field                   | `db.students.updateOne({ name: "Charlie" }, { $unset: { marks: "" } })`              |
| `$inc`         | Increment field                | `db.students.updateOne({ name: "David" }, { $inc: { marks: 5 } })`                   |
| `$mul`         | Multiply value                 | `db.students.updateOne({ name: "Alice" }, { $mul: { marks: 2 } })`                   |
| `$rename`      | Rename field                   | `db.students.updateOne({}, { $rename: { "city": "location" } })`                     |
| `$min`         | Update if new value is smaller | `db.students.updateOne({ name: "Bob" }, { $min: { marks: 70 } })`                    |
| `$max`         | Update if new value is larger  | `db.students.updateOne({ name: "Alice" }, { $max: { marks: 95 } })`                  |
| `$currentDate` | Set current date/time          | `db.students.updateOne({ name: "David" }, { $currentDate: { lastModified: true } })` |

---

## 7️⃣ **Aggregation Operators (Basic)**

| Operator   | Meaning        | Example                                                                                   |
| ---------- | -------------- | ----------------------------------------------------------------------------------------- |
| `$match`   | Filters docs   | `db.students.aggregate([ { $match: { course: "Math" } } ])`                               |
| `$group`   | Groups data    | `db.students.aggregate([ { $group: { _id: "$course", avgMarks: { $avg: "$marks" } } } ])` |
| `$sort`    | Sort results   | `db.students.aggregate([ { $sort: { marks: -1 } } ])`                                     |
| `$project` | Select fields  | `db.students.aggregate([ { $project: { name: 1, marks: 1 } } ])`                          |
| `$limit`   | Limit results  | `db.students.aggregate([ { $limit: 2 } ])`                                                |
| `$skip`    | Skip documents | `db.students.aggregate([ { $skip: 1 } ])`                                                 |

---

✅ These are the **most commonly used MongoDB operators**, with **examples and comments**.

Would you like me to also prepare this in a **PDF cheat sheet format** (like a quick reference table)?
