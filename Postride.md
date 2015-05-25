## Postride Resources

## Save Postride

| URI: | http://api.headmytrip.com/postride/savepostride.json|
|:---|:---|
| Method: | POST|
| Authentication: | [Required](https://github.com/afreshtech/headmytrip/wiki/Authentication) |

###Request Data

| Parameter | Type| Required|
|:---|:---|:---|
| userid| integer| YES|
| fromlocalid| integer| YES|
| tolocalid| integer| YES|
| additionalarea| string/integer| YES|
| amount| integer/float| YES|
| traveldate| date| YES|
| traveltime| time| YES|
| termsconditions| integer (0 or 1)| YES|


Request Examples
```
{
   "userid":"1",
   "fromlocalid":"2",
   "tolocalid":"3",
   "additionalarea":"1,4",
   "amount":"60",
   "traveldate":"2015-05-26",
   "traveltime":"12:52:00",
   "termsconditions":"1"
}
```
Response Example
```
{
  "message": "success"
}
```