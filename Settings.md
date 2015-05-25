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
| email| string/integer| YES|
| makeid| integer| YES|
| modelid| integer| YES|
| carnumber| string/integer| YES|

Request Examples
```
{
   "cityid":"1",
   "fullname":"satheesh as",
   "phone":"9629059297",
   "email":"satheesh@afreshtech.com",
   "makeid":"6",
   "modelid":"2",
   "carnumber":"TN23555"
}
```
Response Example
```
{
   "savesettings":"success",
   "mobileverificationcode":"sent"
}
```