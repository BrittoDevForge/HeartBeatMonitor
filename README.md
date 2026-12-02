[Readme for heartbeatmonitor.md](https://github.com/user-attachments/files/35725181/Readme.for.heartbeatmonitor.md)

---

## What is this / for 

- This is a Springboot application for monitoring external jobs is still working or not
- We can Registor a check for a service and this will give the private post url.
- The URL is called by your service for sucessfull event.

## How to setup

- You need a Java V21
- Spring boot V4
- PostgreDb
- IntellIj IDEA ( you can use any idea i am used this )

### Db setup

- Download and install postgreSql in the official website
- While installing you need to configure username and password and port number
- use your own configuratioin if you configured by yourself , else postgre defaults will be okey , UserName = posgres , password = yours , port = 5432 (default)
- You no need to create the db inside the PostgreDB use the Db command `create database database-name` in the PSQL , 
- in windows the psql is easy to use , but in linux will be hard to confingure
- so in linux use the PgAdmin GUI ( management tool ) 
- create db using the GUI application

---
## How to Start the application

- Start the iDE in first page you click the open button , and open my project folder inside select the `heartbeatmonitor` folder
- OR , you can easy clone my project , click the clone button and past the following link `https://github.com/BrittoDevForge/HeartBeatMonitor.git`
- After Project opened , make sure you are in `Master or Main branch` my project contans 4 branches so if you are in any other in terminal use `git checkout main/master` to switch to woriking clean branch.
- After you can go to applicatioin.properties and replace the database `username` , `password` , `database url` as per your config
- Start the application , The application will run properly

---
## How to create a Check and Pinging 

### My setup

- i am not familiar with curl
- So iam used GUI based network client - Insomnia
- If you are using  curl or anything  dont forgot to replace the portNo 
- i am using port 2505 

### for create a check

```curl
curl -X POST "http://localhost:2505/api/v1/checks/register" \
  -H "Content-Type: application/json" \
  -d '{
	"name": "",
	"intervalSeconds": -20
}'
```

### for pinging 

```curl
curl -X POST "http://localhost:2505/api/v1/ping/W8xcorvIZ7siKK247_P22_viNbZs_Da52OUrOso_czY"
```

- Note : Replace the last endpoint path variable to your pingToken

---
## Sql Logging 

- For See a SQL commands in runtiime You need to go to `application.properties` and look for `spring.jpa.show-sql=true` by changing the boolean value you can swith between logn on and off , true - on , false - off

---
## Fasting The Time

### For Change the Sweeping time

- you can go to the `SweeperServiceClass` and look line no 61 
- you can find `@Scheduled(fixedDelayString = "${heartbeat.sweeper.interval-ms:10000}")`
- You can change the sweep interval time by modifing this

### For Creating a Check 

- While creatig a check you can give the check name and along with the interval time also 
- so you can set the prefered interval time while creating the check

---
## My Endpoints

### 1.Register a check check

- endpoint -> `localhost:2505/api/v1/checks/register`
- request 

```curl
curl -X POST "http://localhost:2505/api/v1/checks/register" \
  -H "Content-Type: application/json" \
  -d '{
	"name": "nighy bacup",
	"intervalSeconds": 3600
}'
```

### 2.Ping Request

- endpoint -> `localhost:2505/api/v1/ping/{pingToken}`
- request :

```curl
curl -X POST "http://localhost:2505/api/v1/ping/W8xcorvIZ7siKK247_P22_viNbZs_Da52OUrOso_czY"
```

### 3.Listing the Checks

- endpoint -> `localhost:2505/api/v1/checks/`
- request:

```curl
curl -X GET "http://localhost:2505/api/v1/checks/?page=0&size=5"
```

### 4.pingHistory

- endpoint -> `localhost:2505/api/v1/checks/pings/11`
- request :

```curl
curl -X GET "http://localhost:2505/api/v1/checks/pings/11?page=0&size=30"
```

---
## Things to know

- I am not used curl before so my curl commadns may broken
- i am changed the spring default portno to `2505` so server will run on that
- for alreat down and recover i just used log statement 
- i am using (zoring os() linux machine so , i persionally faced -> in rare cases, project somtime not builded correct or some needed things may not for windows machine. i apologize for the inconvinence.
- in my project there are 4 branches make sure you are in master/main branch
- i am used JPA for this project , not jdbc

---
## Not Finished / Finished

### Finished

- I am finished the entire project with all Application requrements are met
- i am make some areas simple architcture desision because of time constrains
- i am tested the entire project requrement by manually usign GUI based network client ( Insomnia )
## Not Finished

- I am new to Test , i writed some test Cases , i am tryed, but the build and test failed many times because of wrong test cases ,so i roll back.
- so in this project in main branch there is no test cases are there.

### Unconformed

- because of no test cases i was ,  unable to test the sweeper and ping collision perfectly i used some time based technique manually and in server code to check that , but still that is fully not confromed.
- but i hope my logic will help ( i am using row locking. )

---
### If in Production

- while in production i will use batch processing for sweeper check for even more efficient process ( currently using database indexing approch )
- i will delete the ping histroy by some production rules if it in production i will not keep the ping history.
---
