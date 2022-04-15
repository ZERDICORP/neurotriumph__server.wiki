> Root: [http://188.187.188.37:8000/api/v1/](http://188.187.188.37:8000/api/v1/)

# 🎭 Status List
```
0 | OK
```

# 🎯 Endpoints

## 🟢 GET | Get user

`/user`
```
# Response
{
  "status": <int>,
  "user": {
    "email": <string>
  }
}
```

## 🟢 GET | Get neural networks

`/user/nn/<page:int>`  
`/nn/<page:int>`
```
# Response
{
  "status": <int>,
  "nn": [
    {
      "id": <int>,
      "coeff": <int>,
      "name": <string>
    }
  ]
}
```

## 🟢 GET | Get neural network

`/nn/<id:int>`
```
# Response
{
  "status": <int>,
  "nn": {
    "name": <string>,
    "coeff": <int>,
    "api_root": <string>,
    "active": <boolean>,
    "tests_passed": <int>,
    "tests_failed": <int>
  }
}
```

## 🟡 POST | Register

`/register`
```
# Request
{
  "nickname": <string>,
  "email": <string>,
  "password": <string>
}

# Response
{
  "status": <int>
}
```

## 🟡 POST | Sign In

`/nn`
```
# Request
{
  "login": <string>,
  "password": <string>
}

# Response
{
  "status": <int>,
  "token": <string>,
  "uid": <string>
}
```

## 🟡 POST | Create neural network

`/nn`
```
# Request
{
  "name": <string>,
  "api_root": <string>,
  "api_secret": <string>
}

# Response
{
  "status": <int>,
  "id": <int>
}
```

## 🔵 PUT | Confirmation events

`/user/confirm/<token:string>`  
`/user/delete/confirm/<token:string>`  
`/user/password_update/confirm/<token:string>`  
`/user/email_update/confirm/<token:string>`
```
# Response
{
  "status": <int>
}
```

## 🔵 PUT | Update user

`/user/password`
```
# Request
{
  "password": <string>,
  "new_password": <string>
}

# Response
{
  "status": <int>
}
```

## 🔵 PUT | Update email

`/user/email`
```
# Request
{
  "password": <string>,
  "new_email": <string>
}

# Response
{
  "status": <int>
}
```

## 🔵 PUT | Update NN name

`/nn/<id:int>/name/<new_name:string>`
```
# Response
{
  "status": <int>
}
```

## 🔵 PUT | Update NN active state

`/nn/<id:int>/toggle_activity`
```
# Response
{
  "status": <int>
}
```

## 🔴 DELETE | Delete account

`/user/<password:string>`
```
# Response
{
  "status": <int>
}
```

## 🔴 DELETE | Delete NN

`/nn/<id:int>`
```
# Response
{
  "status": <int>
}
```