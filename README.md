# 🍕 MongoDB Queries – Restaurants Dataset

## 📖 Description
This project contains a collection of **MongoDB queries** executed on the `restaurants` database, which stores data about restaurants in **New York City**.  
The goal of this exercise is to practice working with **filters, projections, sorting, regex, and aggregation operators** in MongoDB.

---

## 🧩 Repository Structure
📂 restaurants-mongodb/
├── restaurants.json # Dataset of restaurants (MongoDB import file)
├── restaurants_queries.js # File containing all MongoDB queries
├── README.md # Project documentation

## ⚙️ Setup and Execution

### 1️⃣ Requirements
- Install **MongoDB** and **mongosh** on your system.
- Clone this repository:
  ```bash
  git clone https://github.com/YoussefEG09/restaurants-mongodb.git
  cd restaurants-mongodb
2️⃣ Import the Dataset
Import the provided JSON file into your MongoDB database:

bash
mongoimport --db restaurants --collection restaurants --file restaurants.json --jsonArray
3️⃣ Run the Queries
To execute all queries automatically:

bash
mongosh < restaurants_queries.js
Or open the Mongo shell manually:

bash
mongosh
use("restaurants");
🔍 Included Queries
The file restaurants_queries.js contains over 30 MongoDB queries, including:

#	Description	Operators Used
1	Show all documents in the collection	.find()
2	Display only restaurant_id, name, borough, cuisine	Projection { field: 1 }
3	Exclude the _id field	{ _id: 0 }
5	Find all restaurants located in the Bronx	{ borough: "Bronx" }
8	Find restaurants with score greater than 90	$gt
9	Find restaurants with score between 80 and 100	$gt, $lt
11	Non-American cuisine, score > 70, longitude < -65.75	$and, $lt, $ne
14	Find names starting with “Wil”	$regex, ^Wil
17	Restaurants in Bronx with American or Chinese cuisine	$in
19	Restaurants not in Staten Island, Queens, Bronx, or Brooklyn	$nin
22	Grade “A”, score 11, and specific ISODate	$elemMatch, ISODate
25	Sort restaurant names in ascending order	.sort({ name: 1 })
30	Restaurants with score divisible by 7	$expr, $mod

🧠 Learning Objectives
Understand the structure of documents and collections in MongoDB.

Apply complex filters using $gt, $lt, $ne, $and, $or, $regex.

Use projections to display specific fields.

Perform sorting with .sort(), and use .skip() and .limit().

Query arrays and embedded documents (grades, address.coord).

Work with date and numeric operators in real-world data queries.

📚 Technoloies Used
🟢 MongoDB 8.2 & IntelliJ Idea

💻 mongosh

✏️ JavaScript (for query scripting)

