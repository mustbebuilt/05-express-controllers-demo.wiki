```javascript
// file system module
const fs = require("fs");
// file system module with Promises API
const fsPromises = require("fs").promises;

function getDogs() {
  var myData = [
    { name: "Fido", breed: "Border Terrier", childFriendly: true },
    { name: "Butch", breed: "Poodle", childFriendly: true },
    { name: "Patch", breed: "Poodle", childFriendly: false },
  ];
  return myData;
}

// Synchronous Example
function getStaff() {
   return JSON.parse(fs.readFileSync("./data/staff.json"));
}

// Unusable callback Synchronous
function getStaff() {
   fs.readFile("./data/staff.json", (err, data) => {
    return data;
   });
}

// Promise examples
function getStaff() {
   const promise = fsPromises
     .readFile("./data/staff.json", "utf-8")
     .then((data) => {
       return JSON.parse(data);
     });
   return promise;
}

// async/await
async function getStaff() {
  const data = await fsPromises.readFile("./data/staff.json", "utf-8");
  if (!data) return [];
  return JSON.parse(data);
}

// export only the getDogs method
module.exports = { getDogs };
// export both getStaff and getDogs
module.exports = { getStaff, getDogs };


```
