# Dust-6 API
| URL | 설명 | 반환 객체 |
|--|--|--|
| /api/dust-status/locations?= | 측정소 전체 목록과 위치 반환 |
| /api/dust-status/location?= | 특정 측정소에서 측정한 최근 24시간 측정 결과 반환 |
| /api/dust/forecast | 미세먼지 예보 |

# MockupAPI
GET /api/station/locations?longitude=138&latitude=36.5 HTTP1.1
```java
{	
    "code" : 200,
    "message" : "Ok",
    "data" : 
    {
  	"stationName" : "창전동",
	"tm" : 8.6
    },
	"stationName" : "설성면"
    	"tm" : 9.3
    }
}
```

GET /api/dust-status/location?longitude=138&latitude=36.5 HTTP1.1
```java
{
    "code": 200,
    "message": "OK",
    "stationName": "종로구",
    "data": 
    [
        {
    	    "dataTime": "2016-04-20 14:00",
  	    "pm10Value": 55,
	    "pm10Grade": 2
        },
    	{
	    "dataTime": "2016-04-20 13:00",
	    "pm10Value": 61,
	    "pm10Grade": 2
	}
    ]
}
```
GET /api/dust/forecast HTTP1.1
```java
{
    "code": 200,
    "message": "OK",
    "stationName": "전국",
    "data": 
    {
        "imageUrls": [
            "http://www.airkorea.or.kr/file/viewImage/?atch_id=56593",
            "http://www.airkorea.or.kr/file/viewImage/?atch_id=56594",
            "http://www.airkorea.or.kr/file/viewImage/?atch_id=56595"
        ],
        "informOverall": "○[미세먼지] 전 권역의 농도가 전일보다 다소 낮을 것으로 예상됨.",
        "informGrade": "서울 : 예보없음,제주 : 예보없음,전남 : 예보없음,전북 : 예보없음"
    }
}
```
# Data Information

## CoordinateDTO
| 속성 | 설명 |
|--|--|
| longitude | 경도 |
| latitude | 위도 |

## DistanceDTO
| 속성 | 설명 |
|--|--|
| stationName | 측정소 이름 |
| tm | 요청한 TM좌표와 측정소간의 거리(km 단위) |

## MesuareDensityDTO
| 속성 | 설명 |
|--|--|
| dataTime | 측정일 |
| pm10Value | 미세먼지(PM10) 농도 |
| pm10Grade:  | 미세먼지(PM10) 24시간 등급 |

## OverallDTO
| 속성 | 설명 |
|--|--|
| List<Stirng> | 가장 최근 미세먼지 이미지 url들 |
| informOverall  | 예보개황 |
| informGrade  | 예보등급 |

## ResponseDTO
| 속성 | 설명 |
|--|--|
| code | 상태 코드 |
| messgae | 메세지 |
| stationName | 측정소 이름 |
| data | API에서 반환된 객체 |