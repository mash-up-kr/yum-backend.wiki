1. signUp

POST - /auth/sign_up
```
Request
{
	"email" : "rldndud123@n.com",
	"password" : "1234",
	"nickname" : "우리조짱"
}

Response
{
    "message": "Success",
    "code": 1
}
```

2.signIn
```
POST - /auth/sign_in

Request
{
	"email" : "rldndud123@n.com",
	"password" : "1234"
}

{
    "message": "Success",
    "code": 1,
    "userId": 2
}
```