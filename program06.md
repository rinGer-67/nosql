# Program 06: Update and Delete Operations in MongoDB

```js
use College

db.createCollection("students")

db.students.insertMany([
  { name: "Ravi",  age: 20, dept: "CSE", marks: 80 },
  { name: "Anu",   age: 21, dept: "ISE", marks: 75 },
  { name: "Kiran", age: 22, dept: "CSE", marks: 85 },
  { name: "Meena", age: 20, dept: "ECE", marks: 70 }
])

db.students.find()

db.students.updateOne(
  { name: "Ravi" },
  { $set: { age: 23 } }
)

db.students.updateMany(
  { dept: "CSE" },
  { $set: { status: "Active" } }
)

db.students.updateOne(
  { name: "Anu" },
  { $inc: { marks: 5 } }
)

db.students.deleteOne({ name: "Meena" })

db.students.deleteMany({ dept: "CSE" })

db.students.deleteMany({})
```
