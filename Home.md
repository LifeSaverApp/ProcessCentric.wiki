# INTRODUCTION TO SERVICE DESIGN AND ENGINEERING
# FINAL PROJECT
## Process Centric Service

The Process Centric layer redirect the request to the proper underlying service or a set of services. Essentially, this layer takes care of updates of the new value of goal entered by the user by passing the value to the storage layer. It calls   the business-logic layer to compare this value to the goal value pre-set in the database. This service also call the storage layer to update goal, and get motivation quote. Developed using RESTful service.

Heroku link @ https://processcentric.herokuapp.com/

## Service Endpoints
### 1. PUT /introsde/processCentric/updateHP

This request updates the health profile value for the user with the personid and compares it with the goal value set.

[Try](https://processcentric.herokuapp.com/introsde/processCentric/updateHP)

Body Request e.g:

```
 { "measureName": "step", "value": "5000" }
```

### 2. PUT /introsde/processCentric/updateGoal

This request updates the value of the goal (sleep, step, water) and uses JSON.

[Try](https://processcentric.herokuapp.com/introsde/processCentric/updateGoal)

Body Request e.g:

```
 { "type": "sleep", "value": 10, "idGoal": 3 }
```

### 3. GET /introsde/processCentric/getQuote

Fetches random quote from Quoteondesign API and uses JSON.

[Try](https://processcentric.herokuapp.com/introsde/processCentric/getQuote)

Response e.g:

```
{
  "quote":"Computer design is quite often merely bad design done on a computer. ",
   "author":"Mike Hicks",
   "id":940,
   "permalink":"http://quotesondesign.com/?p=940"
}
```

### 4. GET /introsde/processCentric/getQuote2

Fetches random quote from Foresmatic API and uses JSON.

[Try](https://processcentric.herokuapp.com/introsde/processCentric/getQuote2)

Response e.g:
```
{
  "quoteText":"The truth is always exciting. Speak it, then. Life is dull without it. ",
   "senderLink":"",
   "senderName":"",
   "quoteLink":"http://forismatic.com/en/27ca9e6162/",
   "quoteAuthor":"Pearl Buck"
}
```
### 5. GET /introsde/processCentric/getPicUrl

Fetches link of a recent photo of athletes from Instagram API and uses JSON.

[Try](https://processcentric.herokuapp.com/introsde/processCentric/getPicUrl)

Response e.g:
```
{"picture_url":"https://scontent.cdninstagram.com/t51.2885-15/s640x640/sh0.08/e35/15875755_1280421115314165_1545132837131255808_n.jpg?ig_cache_key=MTQxOTYwNDg3OTkwMjkzMDc2Nw%3D%3D.2"}
```