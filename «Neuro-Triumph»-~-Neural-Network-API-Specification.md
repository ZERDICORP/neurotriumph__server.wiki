# Introduction 🙌

As you probably already understood, by adding your neural network to our platform, you essentially specify the server address with the **API of your neural network**.  

Thus, during testing, messages from the **test object** (real user) will be sent to **your API**.  
It is **your responsibility** to respond to this request in a specific format (this is essentially the **API specification**).

# API Secret 🔐

To **protect** your API, you must also provide a password for your API.  
It is specified when creating a neural network and is called "api secret".  
When sending a request to your API, we will put it **in the header**:

```
API-Secret: <your api secret>
```

# Endpoints 🎯

### 🟡 POST | Reply to message

> It is when sending a message to this endpoint that your **neural network** must process the message from the request and place its answer in the HTTP response.

`/reply`
```
# Request
{
  "message": <string>
}

# Response
{
  "message": <string>
}
```



