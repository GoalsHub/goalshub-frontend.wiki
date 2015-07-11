## Get token ##

```
POST /tokens.json HTTP/1.1
Host: sleepy-castle-1003.herokuapp.com
Content-Type: application/json

{
    "email":"vladimir.legkunets@gmail.com",
    "password":"goalshub8"
}
```

## Get goals list ## 

```
GET /goals.json HTTP/1.1
Host: sleepy-castle-1003.herokuapp.com
Content-Type: application/json
X-Account-Name: vladimir.legkunets@gmail.com
X-Api-Key: NUsuvrgk5t6e9PktiNkr
```