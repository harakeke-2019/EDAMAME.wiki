### Use this as a guide for the data.  
### Details of seed information below.


***
_NOTE: The below diagram is up to date (as of 4:50pm Monday), but please see the tables BELOW for up to date information_

![data model v2](https://github.com/harakeke-2019/EDAMAME/blob/dev/datamodelv2.png)


***

### Users

id | name | surname | hash | role
---|------|---------|------|------
1  | Jane | Doe     |  #   | facilitator
2  | John | Doe     |  #   | student

### Cohorts

id | name      | year | campus
---|-----------|------|------
1  | Harakeke  | 2019 | Auckland

### Students

id | user_id | cohort_id | name
---|---------|-----------|-----
1  |    2    |     1     | John


### Assessments

id | module_id  | title | description | link
---|------------|-------|-------------|------
1 | 1 | 1. Use Git and terminal commands to manage a code base | desc | link
2 | 1 | 2. Use npm to manage library dependencies | desc | link
7 | 2 | 1. Produce and deploy a tested HTTP server with a restful JSON API | desc | link
8 | 2 | 2. Create both server and client code that consumes a HTTP API | desc | link
13 | 3 | 1. Manage a programming team using agile management techniques | desc | link
14 | 3 | 2. Give and receive constructive feedback to/from team mates | desc | link
19 | 4 | 1. Create and follow a self-directed learning and personal development plan | desc | link 
20 | 4 | 2. Practice attentive listening and intentional clarifying questions | desc | link 

### Students_Assessments

id | student_id  | assessment_id | status_id | evidence | date_modified
---|-------------|---------------|-----------|----------|--------------
1 | 1 | 1 | 4 | evidence | date
1 | 1 | 2 | 2 | evidence | date  
1 | 1 | 3 | 2 | evidence | date  
1 | 1 | 4 | 1 | evidence | date   

### Modules

id |title
---|-----
1 | Module 1: Core Programming
2 | Module 2: Web development
3 | Module 3: Teamwork & Leadership
4 | Module 4: Human Skills  

### Exercises

id | assessment_id | title 
---|-----------|------
1 | 1 | https://github.com/dev-academy-challenges/taxonomic-routing
2 | 2 | https://github.com/dev-academy-challenges/knex-relationships-stories
3 | 3 | https://github.com/dev-academy-challenges/jwt-auth 
4 | 4 | https://github.com/dev-academy-challenges/knex-relationships-stories
5 | 5 | https://github.com/dev-academy-challenges/pupparazzi
6 | 6 | https://github.com/dev-academy-challenges/ascii-art-reader
7 | 7 | https://github.com/dev-academy-challenges/sweet-as-beers
8 | 8 | https://github.com/dev-academy-challenges/react-to-web-api
9 | 9 | external api
10 | 10 | whole cohort project 
11 | 11 | whole cohort project 
12 | 12 | https://github.com/dev-academy-challenges/async-redux-stories
13 | 13 | https://github.com/dev-academy-challenges/jwt-auth
14 | 14 | group projects
15 | 15 | group projects
16 | 16 | final project presentations
17 | 17 | https://github.com/dev-academy-challenges/lightning-talks
18 | 18 | final projects
19 | 19 | https://github.com/dev-academy-challenges/lightning-talks
20 | 20 | observation
21 | 21 | observation
22 | 22 | observation
23 | 23 | deep dive with human skills facilitator
24 | 24 | observation


### Statuses

id | name
---|------
1 | not started
2 | in progress
3 | done - awaiting review
4 | completed


