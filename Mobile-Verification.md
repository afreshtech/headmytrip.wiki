## Mobile Verification

## Mobile Verification Resources

| URI: | http://api.headmytrip.com/mobileverify/verificationcode.json |
|:---|:---|
| Method: | Post |
| Authentication: | [Required](https://github.com/afreshtech/headmytrip/wiki/Authentication) |

###Request Data

| Parameter | Type| Required|
|:---|:---|:---|
| mobileno | integer| YES|

Request Examples
```
{
    "mobileno":"9629059297"
}
```

Response Example
```
{
  "mobileno": "9629059297",
  "verifycode": "71338"
}
```