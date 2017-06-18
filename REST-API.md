HyybridSpace uses a standard REST API based on express.js on NodeJS

**This guide is only meant for developers that want to make third party applications to connect to the service**

## Get results:
The search call is used to get all evaluations 

Get all evaluations:
```
curl http://127.0.0.1:3000/api/search
{"status":"success","data":[{"evalid":1,"person":1,"team":"Lag 1"
```

### Filter results
We are able to filter the results based on any of the parameters we get from doing the previous call. Some of the most useful are:
- person
- team
- collection

Get all evaluations of a person:
```
# Get evaluations for person 1:
curl http://127.0.0.1:3000/api/search?person=1

{"status":"success","data":[{"evalid":1,"person":1,"team":"Lag 1",
```
Get all evaluations of a person in a spesific team (person '1' team 'Lag 1'):  
```
curl "http://127.0.0.1:3000/api/search?person=1&team=Lag+1"
{"status":"success","data":[{"evalid":1,"person":1,"team":"Lag 1","collection":"Ving68","x":2,"y"
```

## Add evaluation:
When adding an evaluation, there must be a user sat up, with a password.
```
# Adding evaluation for person 1
curl --data "person=1&x=22&y=3&slider1=2&slider2=3&comment=test2&password=heihei" http://127.0.0.1:3000/api/evaluation

{"status":"success","message":"Inserted one evaluation"}
```
Edit evaluation:
```
# Edit data of evaluation 4
curl -X PUT --data "person=2&x=99&y=77&slider1=10&slider2=20&comment=edited" http://127.0.0.1:3000/api/evaluation/4

{"status":"success","message":"Updated evaluation"}
```
Delete evaluation:
```
# Deleting evaluation 1
curl -X DELETE http://127.0.0.1:3000/api/evaluation/1

{"status":"success","message":"Removed 1 evaluation"}
```

### Persons
We can modify the people in the database through `/api/persons`. We also have `/api/person/:id` to access a spesific person.

These function similar to the evaluation API calls, so the similar curl statements can be used against these

Here is a brief overview:

Get all persons:
```
$ curl http://127.0.0.1:3000/api/persons
{"status":"success","data":[{"person":1,"team":"Lag 1","collection":"Ving68"}],"message":"Retrieved ALL persons"}
```
Get spesific person, via their ID number:
```
# Getting person 1
$ curl http://127.0.0.1:3000/api/person/1
{"status":"success","data":[{"person":1,"team":"Lag 1","collection":"Ving68"}],"message":"Retrieved ALL persons"}
```
Create an a new person in the database:
```
$ curl --data "person=4&team=ST5&collection=USAF&password=mypass" http://127.0.0.1:3000/api/person
{"status":"success","message":"Inserted one person"}
```

Updating information on an existing person:
```
$ curl -X PUT --data "team=ST6&collection=Marines" http://127.0.0.1:3000/api/person/1
{"status":"success","message":"Updated person"}
```
Delete person:
```
$ curl -X DELETE http://127.0.0.1:3000/api/person/4
{"status":"success","message":"Removed 1 person"}
```
```
router.get('/persons', db.getAllPersons);
router.get('/person/:id', db.getSinglePerson);
router.post('/person', db.createPerson);
router.put('/person/:id', db.updatePerson);
router.delete('/person/:id', db.removePerson);
```