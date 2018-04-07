# User Service

service for mobile application.

### Prerequisites

You will need:

[JDK 8](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

[Maven](http://maven.apache.org/download.cgi)

### How to run this project
```
git clone https://github.com/krydtin/user-service.git
```
```
cd user-service
```
```
mvn spring-boot:run
```
  or

```
mvn clean install
java -jar target/user-service.jar
```

### Registration
`HTTP POST /signup`

Body

```
{
	"username":"admin",
	"password":"password",
	"address": "Bangkok",
	"phone": "021234567",
	"salary": 20000
}
```

### Signin
`HTTP POST /signin`

Body

```
{
	"username":"admin",
	"password":"password"
}
```

### Get User
`HTTP GET /users/:username`

Headers

`Authorization: Bearer <token>`

### Note
**This project run a H2 database in In-Memory mode.