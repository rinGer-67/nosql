# Program 04: Insert Student Records and Perform Basic Queries

```js
use school

db.createCollection("students")

db.students.insertMany([
  { rollNo: "1DT22IS098", name: "Anita",  age: 21, department: "ECE", marks: 89 },
  { rollNo: "1DT22IS093", name: "Vikram", age: 22, department: "CSE", marks: 56 },
  { rollNo: "1DT22IS094", name: "Sneha",  age: 20, department: "ME",  marks: 88 }
])

db.students.find()

db.students.find().pretty()

db.students.find({ department: "CSE" })

db.students.find({ marks: { $gt: 80 } })

db.students.find({}, { name: 1, marks: 1, _id: 0 })

db.students.findOne({ rollNo: "1DT22IS093" })

db.students.updateOne(
  { rollNo: "1DT22IS093" },
  { $set: { marks: 82 } }
)

db.students.deleteOne({ rollNo: "1DT22IS093" })
```
