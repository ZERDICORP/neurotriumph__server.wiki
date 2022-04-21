> Root: [http://188.187.188.37:8000/api/v1/](http://188.187.188.37:8000/api/v1/)

## 🟢 GET | Get user

`/user`
```
# Response
{
  "email": <string>
}
```

## 🟢 GET | Get neural networks

`/user/nn/all/<page:int>`  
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

## 🟢 GET | Get neural network

`/user/nn/<id:int>`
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

## 🟢 GET | Refresh token

`/user/refresh_token`
```
# Response
{
  "token": <string>
}
```

## 🟡 POST | Register

`/register`
```
# Request
{
  "email": <string>,
  "password": <string>
}
```

## 🟡 POST | Login

`/login`
```
# Request
{
  "email": <string>,
  "password": <string>
}

# Response
{
  "token": <string>,
  "uid": <int>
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
  "id": <int>
}
```

## 🔵 PUT | Confirmation events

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

## 🔵 PUT | Update user password

`/user/password`
```
# Request
{
  "password": <string>,
  "new_password": <string>
}
```

## 🔵 PUT | Update user email

`/user/email`
```
# Request
{
  "password": <string>,
  "new_email": <string>
}
```

## 🔵 PUT | Update NN name

`/user/nn/name`
```
# Request
{
  "id": <int>,
  "new_name": <string>
}
```

## 🔵 PUT | Update NN API root

`/user/nn/api_root`
```
# Request
{
  "id": <int>,
  "new_api_root": <string>
}
```

## 🔵 PUT | Update NN API secret

`/user/nn/api_secret`
```
# Request
{
  "id": <int>,
  "new_api_secret": <string>
}
```

## 🔵 PUT | Update NN active state

`/user/nn/toggle_activity`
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