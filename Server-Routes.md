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

`example return from postman here`
     
### PUT /assessments/:id  
  
  
Updates assessment evidence information in the database

`example data needed from client side`
```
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

`example return from postman here`  
  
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

```
{
    "id": 1,
    "name": "Harakeke",
    "year": 2019,
    "campus": "Auckland"
}
```

### GET /cohorts

Returns all cohorts in an array. Currently only returning name and year of each cohort.

```
[
    {
        "name": "Harakeke",
        "year": 2019
    }
]
```

