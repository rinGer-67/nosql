# Program 03: Find Maximum Temperature in a Weather Dataset

```js
use weatherDB

db.createCollection("weather")

db.weather.insertMany([
  { city: "Bangalore", date: "2026-04-20", temperature: 30 },
  { city: "Bangalore", date: "2026-04-21", temperature: 32 },
  { city: "Bangalore", date: "2026-04-22", temperature: 29 },
  { city: "Mysore",    date: "2026-04-21", temperature: 35 },
  { city: "Mysore",    date: "2026-04-22", temperature: 33 }
])

db.weather.aggregate([
  { $group: { _id: null, maxTemperature: { $max: "$temperature" } } }
])

db.weather.aggregate([
  { $group: { _id: "$city", maxTemperature: { $max: "$temperature" } } }
])

db.weather.find().sort({ temperature: -1 }).limit(1)
```
