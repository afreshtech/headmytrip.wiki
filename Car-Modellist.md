## Car Modellist

## Car Model-list Resources

| URI: | http://api.headmytrip.com/carmodel/carmodellist.json|
|:---|:---|
| Method: | Post |
| Authentication: | [Required](https://github.com/afreshtech/headmytrip/wiki/Authentication) |

###Request Data

| Parameter | Type| Required|
|:---|:---|:---|
| makeid| integer| YES|
| makename | string| YES|

Request Examples
```
{
    "makeid": "6",
    "makename": "Suzuki"
}
```
Response Example
```
[
  {
    "modelid": "71",
    "modelname": "Belta",
    "makeid": "6"
  },
  {
    "modelid": "97",
    "modelname": "Allion",
    "makeid": "6"
  }
]
```