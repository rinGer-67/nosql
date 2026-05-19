# Program 05: Aggregation Pipeline – Group by Department and Count Students

```js
use College

db.createCollection("students")

db.students.insertMany([
  { rollNo: "1DT22IS001", name: "Rahul", department: "ISE", marks: 85 },
  { rollNo: "1DT22IS002", name: "Anita", department: "ECE", marks: 90 },
  { rollNo: "1DT22IS003", name: "Meena", department: "ISE", marks: 78 },
  { rollNo: "1DT22IS004", name: "Arun",  department: "CSE", marks: 88 },
  { rollNo: "1DT22IS005", name: "Kiran", department: "ECE", marks: 76 }
])

db.students.aggregate([
  { $group: { _id: "$department", totalStudents: { $sum: 1 } } }
])
```
