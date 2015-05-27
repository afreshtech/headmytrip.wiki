## Area List

## Area List Resources

| URI: | http://api.headmytrip.com/area/arealist.json |
|:---|:---|
| Method: | Post |
| Authentication: | [Required](https://github.com/afreshtech/headmytrip/wiki/Authentication) |

###Request Data

| Parameter | Type| Required|
|:---|:---|:---|
| cityid | integer| YES|
| cityname | string| YES|

Request Examples
```
{
    "cityid":"1",
    "cityname":"chennai"
}
```
Response Example
```
[
  {
      "areaid": "1",
      "areaname": "Puzhuthivakam",
      "cityid": "1"
  }
]
```