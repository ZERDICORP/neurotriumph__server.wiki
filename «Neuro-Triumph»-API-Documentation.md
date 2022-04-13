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

`/user/neuralnetworks/<page>`  
`/neuralnetworks/<page>`
```
# Response
{
  "status": <int>,
  "neuralnetworks": [
    {
      "id": <int>,
      "coeff": <int>,
      "name": <string>
    }
  ]
}
```

## 🟢 GET | Get neural network

`/neuralnetwork/<id>`
```
# Response
{
  "status": <int>,
  "neuralnetwork": {
    "name": <string>,
    "coeff": <int>,
    "api_root": <string>,
    "active": <boolean>,
    "tests_passed": <int>,
    "tests_failed": <int>
  }
}
```

## 🟡 POST | ...

`/`
```
# Request
{
  ...
}

# Response
{
  "status": <int>
}
```

## 🔵 PUT | ...

`/`
```
# Request
{
  ...
}

# Response
{
  "status": <int>
}
```

## 🔴 DELETE | ...

`/`
```
# Request
{
  ...
}

# Response
{
  "status": <int>
}
```