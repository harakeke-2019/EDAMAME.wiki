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
    },
    {
        "id": 6,
        "title": "6. Build a Command Line Interface tool",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 7,
        "title": "1. Produce and deploy a tested HTTP server with a restful JSON API",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 8,
        "title": "2. Create both server and client code that consumes a HTTP API",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 9,
        "title": "3. Create a rich client application using React and Redux",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 10,
        "title": "4. Create a responsive website using HTML and CSS",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 11,
        "title": "5. Use routing libraries to manage large client and server code bases",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 12,
        "title": "6. Secure a web application using Authentication libraries",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 13,
        "title": "1. Manage a programming team using agile management techniques",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 14,
        "title": "2. Give and receive constructive feedback to/from team mates",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 15,
        "title": "3. Present a technical project to a non-technical audience",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 16,
        "title": "4. Research a novel technology and teach it to others",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 17,
        "title": "5. Deliver a code review and provide technical feedback",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 18,
        "title": "6. Review a presentation and provide meaningful feedback",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 19,
        "title": "1. Create and follow a self-directed learning and personal development plan",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 20,
        "title": "2. Practice attentive listening and intentional clarifying questions",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 21,
        "title": "3. Display inclusive and supportive behaviour towards all team mates",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 22,
        "title": "4. Resolve interpersonal conflict in a technical project",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 23,
        "title": "5. Hold a difficult conversation",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    },
    {
        "id": 24,
        "title": "6. Actively contribute to creating a productive and inclusive team culture",
        "module_id": 1,
        "description": "desc",
        "link": "link",
        "week_day": "weekday"
    }
]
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