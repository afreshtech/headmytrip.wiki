## Booking Car

## Booking Resources

| URI: | http://api.headmytrip.com/booking/bookcar.json |
|:---|:---|
| Method: | Post |
| Authentication: | [Required](https://github.com/afreshtech/headmytrip/wiki/Authentication) |

###Request Data

| Parameter | Type| Required|
|:---|:---|:---|
| postid | integer | YES|
| finderid | integer | YES|

Request Examples
```
{
    "postid": "1",
    "finderid": "2"
}
```
Response Example
```
{
  "message": "success",
  "bookingstatus": "success"
}
```