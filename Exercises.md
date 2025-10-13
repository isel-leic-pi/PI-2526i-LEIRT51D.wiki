

## 1. JavaScript Functions

### 1.1 `filterProperties(propNames,obj)`

Receives a string array in `propNames` and an object in `obj`.  
Returns a new object with the properties from `obj` whose names are present in `propNames`.  
If `propNames` contains names that do not exist in `obj`, those properties are not added to the returned object.

**Example:**

```javascript
const o = {a: 1, b: 'Thor', c: [1,2,3], d: {x: 10}, e: 2, f: 'Captain America'}

const props = ['b', 'd', 'g', 'a']
const oFiltered = filterProperties(props, o)
// oFiltered: {a: 1, b: 'Thor', d: {x: 10}}
```
### 1.2 `filterPropertiesN(propNames,objs)`

Receives a string array in `propNames` and an object array in `objs`.  
Returns a new object array with objects produced by applying the `filterProperties` function with `propNames` to each object in `objs`.

**NOTE:** In this implementation, the usage of any cycle instruction (`for`/`while`) or the `Array.forEach` method reduces the grade by 50%.

**Example:**

```javascript
const objs = [
   {a: 1, b: 'Thor', c: [1,2,3], d: {x: 10}, e: 2, f: 'Captain America'},
   {b: 'Hulk', a: [1,2,3], d: {x: 10}, e: 2, g: false}, 
   {x: 'Vision', y: false}
]

const props = ['b', 'd', 'g', 'a']
const objsFiltered = filterPropertiesN(props, objs)
/*
 objsFiltered: [
   {a: 1, b: 'Thor', d: {x: 10}},
   {b: 'Hulk', a: [1,2,3], d: {x: 10}, g: false}, 
   { }
 ]
*/

   ```

## 2. Console Customization

### 2.1 Override `console.log`

Write a JavaScript function that overrides the default `console.log` behavior so that every message logged to the console is automatically prefixed with the current date and time.  

**Note:** You can use `Date()` to get a string with the current date and time in the default format.  

**Example:**

```javascript
console.log("Hello, world!");
```
Output:
```
Mon Sep 15 2025 10:42:30 GMT+0000 (Coordinated Universal Time) - Hello, world!
```

## 3. Modularity and Testing

### 3.1 ECMAScript Module

Include the two functions from **Exercise 1** in an **ECMAScript module** so that they can be imported and reused.  
Create a separate module containing example code that imports this module and demonstrates how to call the functions.  

### 3.2 Unit Tests with Mocha

Write a set of **unit tests** for the functions from **Exercise 1** using the **Mocha** testing framework.  
The tests should verify that each function behaves correctly with various inputs, including edge cases.

---

## 4. Asynchronous Programming – Promises

### 4.1 File System with Promises

Using the Node.js promises API for file access, write a program that reads the contents of file [liga.json](https://github.com/isel-leic-pi/PI-2526i-LEIRT51D/blob/main/json/liga.json), which contains information about the current standings of the first league in JSON format, and then creates file **liga10goals.json** with the teams that have scored more than 10 goals.  

### 4.2 Fetch API

Using the fetch function, write a program that makes an HTTP request to obtain information about animated movies and saves the names of all the movies in a JSON file. To get the list of movies, make an HTTP request to:  https://api.sampleapis.com/movies/animation

**Note:** You should use the functions `JSON.parse` and `JSON.stringify` when reading from or writing to JSON files.

---

### 5. Web API with Express

#### 5.1 Student Management API

Using the **Express** library in Node.js, create a **Web API** to manage a collection of students stored in memory (using an array). Each student must have the following properties:

- `id` – automatically generated unique identifier
- `name` – string representing the student's name
- `number` – numeric student number

---

#### Requirements

The API must support the following operations:

| HTTP Method | Path Template              | Description                                                                 |
|--------------|------------------------|-----------------------------------------------------------------------------|
| GET          | `/students`            | Returns all students. Supports a query string parameter `limit` to restrict the number of students returned. |
| GET          | `/students/:id`        | Returns the student with the specified `id`.                               |
| POST         | `/students`            | Creates a new student. Requires a JSON body with `name` and `number`.      |

---

#### Additional Notes

- All responses must be in **JSON format**.
- The API should handle errors properly, returning meaningful error messages (e.g. "Student not found", "Invalid data").
- The server must run on **port 3000**.
- Students must be stored **in memory** (not in a database), using an array.

---

#### Example Request Body for Creating a Student
`POST /students`
```json
{
  "name": "Ana Silva",
  "number": 12345
}
```

#### Example Response Body
```json
{
  "id": 1,
  "name": "Ana Silva",
  "number": 12345
}
```

