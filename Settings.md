## Settings Resources

## Save settings

| URI: | http://api.headmytrip.com/settings/savesettings.json|
|:---|:---|
| Method: | POST|
| Authentication: | [Required](https://github.com/afreshtech/headmytrip/wiki/Authentication) |

###Request Data

| Parameter | Type| Required|
|:---|:---|:---|
| cityid | integer| YES|
| fullname | string| YES|
| phone| string| YES|
| gender| string| YES|
| email| string/integer| YES|
| makeid| integer| YES|
| modelid| integer| YES|
| carnumber| string/integer| YES|

Request Examples
```
{
   "userid":"0",
   "cityid":"1",
   "fullname":"satheesh as",
   "phone":"9629059297",
   "gender":"M",
   "email":"satheesh@afreshtech.com",
   "makeid":"6",
   "modelid":"2",
   "carnumber":"TN23555"
}
```
Response Example
```
[
  {
    "userid": "7",
    "cityid": "1",
    "fullname": "satheesh as",
    "phone": "9629059297",
    "gender":"M",
    "isphoneverified": "0",
    "phoneverificationcode": "23618",
    "email": "satheesh@afreshtech.com",
    "makeid": "6",
    "modelid": "2",
    "carnumber": "TN23555",
    "createddate": "2015-05-25 03:26:07"
  }
]
```