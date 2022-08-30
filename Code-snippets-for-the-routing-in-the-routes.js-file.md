```javascript
const myControllers = require("../controllers/controllers.js");

var dogData = myControllers.getDogs();

// dogs route
router.get("/dogs", (req, res) => {
  return res.render("dogs-loop", {
    title: "Looping Data with EJS",
    dogs: dogData,
   });
});

// Asynchronous staff route example
router.get("/staff", (req, res) => {
   fs.readFile("./data/staff.json", (err, data) => {
     return res.render("staff-loop", {
       title: "Staff Data",
       staffList: JSON.parse(data),
     });
   });
});

// staff route
router.get("/staff", (req, res) => {
  return res.render("staff-loop", {
    title: "Staff Data",
    staffList: staffData,
  });
});

// Synchronous
var staffData = myControllers.getStaff();

// Asynchronous;
var staffData = fs.readFile("./data/staff.json", (err, data) => {
   return JSON.parse(data);
});

// Using a Promise
var staffDataPromise = myControllers.getStaff();
var staffData = [];
staffDataPromise.then(function (data) {
  staffData = data;
});

// Using async/await
var staffData = [];
var staffDataPromise = async () => {
  staffData = await myControllers.getStaff();
};
staffDataPromise();

// Posting Route
router.post("/search", function (req, res) {
  console.info("posted");
  console.dir(req.body);
  console.info(req.body.searchValue);
  return res.render("search", {
    title: "Sample of Posting Data",
    msg: req.body.searchValue,
  });
});


```