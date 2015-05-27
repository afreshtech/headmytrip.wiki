## Local List

## Local List Resources

| URI: | http://api.headmytrip.com/local/locallist.json |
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
      "localid": "1",
      "localname": "Puzhuthivakam",
      "cityid": "1"
  }
]
```