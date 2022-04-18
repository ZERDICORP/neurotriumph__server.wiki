> Root: [http://188.187.188.37:8000/api/v1/](http://188.187.188.37:8000/api/v1/)

# 🎭 Status List
```
0 | OK
```

# 🎯 Endpoints

## 🟢 GET    | Get user

`/user`
```
# Response
{
  "email": <string>
}
```

## 🟢 GET    | Get neural networks

`/user/nn/<page:int>`  
`/nn/<page:int>`
```
# Response
[
  {
    "id": <int>,
    "coeff": <int>,
    "name": <string>
  }
]
```

## 🟢 GET    | Get neural network

`/nn/<id:int>`
```
# Response
{
  "name": <string>,
  "coeff": <int>,
  "api_root": <string>,
  "api_secret": <string>,
  "active": <boolean>,
  "tests_passed": <int>,
  "tests_failed": <int>
}
```

## 🟡 POST   | Register

`/register`
```
# Request
{
  "email": <string>,
  "password": <string>
}
```

## 🟡 POST   | Sign In

`/nn`
```
# Request
{
  "login": <string>,
  "password": <string>
}

# Response
{
  "token": <string>,
  "uid": <string>
}
```

## 🟡 POST   | Create neural network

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
  "id": <int>
}
```

## 🔵 PUT    | Confirmation events

`/user/confirm`  
`/user/delete/confirm`  
`/user/password_update/confirm`  
`/user/email_update/confirm`
```
# Request
{
  "token": <string>
}
```

## 🔵 PUT    | Update user password

`/user/password`
```
# Request
{
  "password": <string>,
  "new_password": <string>
}
```

## 🔵 PUT    | Update user email

`/user/email`
```
# Request
{
  "password": <string>,
  "new_email": <string>
}
```

## 🔵 PUT    | Update NN name

`/nn/name`
```
# Request
{
  "id": <int>,
  "new_name": <string>
}
```

## 🔵 PUT    | Update NN API root

`/nn/api_root`
```
# Request
{
  "id": <int>,
  "new_api_root": <string>
}
```

## 🔵 PUT    | Update NN API secret

`/nn/api_secret`
```
# Request
{
  "id": <int>,
  "new_api_secret": <string>
}
```

## 🔵 PUT    | Update NN active state

`/nn/toggle_activity`
```
# Request
{
  "id": <int>
}
```

## 🔴 DELETE | Delete account

`/user`
```
# Request
{
  "password": <string>
}
```

## 🔴 DELETE | Delete NN

`/nn`
```
# Request
{
  "id": <int>
}
```