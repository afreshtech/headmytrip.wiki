## Find Ride

## Find Ride Resources

| URI: | http://api.headmytrip.com/search/findride.json |
|:---|:---|
| Method: | Post |
| Authentication: | [Required](https://github.com/afreshtech/headmytrip/wiki/Authentication) |

###Request Data

| Parameter | Type| Required|
|:---|:---|:---|
| fromareaid | integer | YES |
| toareaid | integer | YES |
| date | date | YES |
| gender| string| NO|

Request Examples with out gender
```
{
    "fromareaid":"4",
    "toareaid":"3",
    "date":"2015-05-26"
}
```
Request Examples with gender
```
{
    "fromareaid":"4",
    "toareaid":"3",
    "date":"2015-05-26",
     "gender":"F"
}
```





Response Example
```
[
  {
    "postid": "1",
    "userid": "1",
    "fromlocalid": "4",
    "tolocalid": "3",
    "additionalarea": "0",
    "amount": "50",
    "traveldate": "2015-05-26",
    "traveltime": "12:12:00",
    "termsconditions": "1",
    "posteddate": "2015-05-26 02:00:00",
    "fromlocation": "NGO colony",
    "tolocation": "matupalayam",
    "vialist": 0
  },
  {
    "postid": "4",
    "userid": "1",
    "fromlocalid": "1",
    "tolocalid": "3",
    "additionalarea": "4,6",
    "amount": "60",
    "traveldate": "2015-05-26",
    "traveltime": "12:52:00",
    "termsconditions": "1",
    "posteddate": "2015-05-25 05:01:10",
    "fromlocation": "Guindy",
    "tolocation": "matupalayam",
    "vialist": 
    [
      {
        "areaid": "4",
        "areaname": "NGO colony",
        "cityid": "1"
      },
      {
        "areaid": "6",
        "areaname": "brindavanam",
        "cityid": "1"
      }
    ]
  }
]
```
Zero search result response example 
```
[]

```