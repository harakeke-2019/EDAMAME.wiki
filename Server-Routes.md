**GET /**  
Gets the bundle. All other non-api routes also return the bundle.

***

## 📚 Students Dashboard View 📚
  
### GET /students/:id?view=weekly  
Returns the dashboard in weekly view for the individual student 

`example return from postman here`

### GET /students/:id?view=modules   
Returns the dashboard in modules view for the individual student 

`example return from postman here`
  
## 📝 Individual Assessment View 📝
  
### GET /assessments/:id  
 
Returns the individual assessment and form for evidence 

```js
[
    {
        "id": 1,
        "module_id": 1,
        "title": "1. Use Git and terminal commands to manage a code base",
        "description": "desc",
        "link": "link",
        "week_day": "weekday",
        "student_id": 1,
        "assessment_id": 1,
        "status_id": 4,
        "evidence": "evidence",
        "date_modified": "date"
    }
]
```

### PUT /assessments/:id  
  
  
Updates assessment evidence information in the database

```js
{ "evidence": "new evidence",
"date": "20191123" }
```

`example data request used in postman here`

postman PUT request:
![https://i.ibb.co/CH0x6L1/postman-assessment-PUT-route.png](https://i.ibb.co/CH0x6L1/postman-assessment-PUT-route.png)


This should updates the 'student_assessments'
database
![https://i.ibb.co/BK003rT/DB.png](https://i.ibb.co/BK003rT/DB.png)



## Other Assessment Routes  

### GET /assessments  
Returns all the assessment data  

```js
[
    {
        "id": 1,
        "title": "1. Use Git and terminal commands to manage a code base",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 2,
        "title": "2. Use npm to manage library dependencies",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 3,
        "title": "3. Create well structured and tested code using JavaScript ES6",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 4,
        "title": "4. Design, build and use a relational database to persist data",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 5,
        "title": "5. Create code which reads and writes to the filesystem",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    }
...
```

## 🔐 Auth Routes 🔐
  
All routes prefixed with `/api/v1/auth`     

### POST /signin
  
Sends user sign in information

`example data request used in postman here`  

  
### POST /register  

Creates user registration information in the database

`example data request used in postman here`

## Cohort Routes

### GET /cohorts/:id

Returns specific cohort by cohort id

```js
{
    "id": 1,
    "name": "Harakeke",
    "year": 2019,
    "campus": "Auckland"
}
```

### GET /cohorts

Returns all cohorts in an array. Currently only returning name and year of each cohort.

```js
[
    {
        "name": "Harakeke",
        "year": 2019
    }
]
```