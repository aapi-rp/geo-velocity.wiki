Robert Phillips (Engineering)

## General

My initial thought of the requirement was I was going to build Geo Velocity in some form, and by the time I got to the bottom of the requirement I realized you guys had the same product manager I did and they went to the same conference, so I got the requirement pretty quick.  That was a joke.  So, with my understanding of the requirement being GV, I started getting deep into the requirement.  Due to some college testing flare thrown into the requirement, I realized there was some gaps.  The first gap I noticed is that it was not explicitly stated that precedingIpAccess, and subsequentIpAccess where being compared to currentGeo.  I assumed this for the project.

I assumed that precedingIpAccess was before currentGeo, and subsequentIpAccess was after currentGeo, but technically this could mean something completely different, and I could have been off base, hopefully I was correct in my assumption.  In a real world scenario, I would get more clarification on the requirements.

The example had a few mistakes based on the above assumptions, we will start with the most obvious first, where the submitted timestamp matched the preceding timestamp of 1514764800.  Because this was my first time looking at the requirements, I wanted to tackle this issue to help me better understand the requirement requested of me (Correct examples are worth 1000 words).  I realized I had the necessary data to help me come to an accurate conclusion and straighten out the requirements for a more complete understanding.

## Calculation Breakdown

To solve the issue I needed 3 items, because this mistake was in precedingIpAccess, lets call the incorrect timestamp the start time, and lets call the currentGeo the end timestamp.  So I needed the following to solve the issue:

* End Timestamp
* MPH
* Distance based on lat long for start and finish destinations

I got the distance from lat long on both currentGeo and precedingIpAccess using the Haversine formula as suggested in the requirement.

I created the following equation to solve it: StartTime = Endtime - (Distance / MPH)
```
Hours = (1320.4754386552743 / 55)
Hours = 24.0086443392
Hours in Seconds = 86431
StartTime = 1514764800 - 86431
StartTime = 1514678369
```

Due to rounding and data types, the method below is about 31 seconds more when it renders the end result programmatically than if you calculate it manually as stated above. 

```
func GetEndTimeFromDistanceAndSpeed(distance float64, MPH float64, endTime int64) (float64, time.Time) {
	travelTime := distance / MPH
	return travelTime, time.Unix(endTime, 0).Add(-time.Hour * time.Duration(travelTime))
}
```

Thus I got my answer at 1514678369 manually and 1514678400 programmatically and subsequently, I also had a better understanding of the project.  But wait there seemed to be another nagging issue.  travelToCurrentGeoSuspicious was true, but how could that be if precedingIpAccess would precede currentGeo and subsequentIpAccess would be subsequent to currentGeo.  So TravelToCurrentGeoSuspicioous (travel to currentGeo from preceding) and travelFromCurrentGeoSuspicious (travel from currentGeo to subsequent)  If this is the case then travelFromCurrentGeoSuspicious should be true, at least based on the speed.  I concluded something had to be wrong, and the speed looked pretty interesting as well, so I wanted to validate speed just for the sake of completeness.  Once I worked out the speed, TravelToCurrentGeoSuspicious and TravelFromCurrentGeoSuspicious would be obvious considering that to figure these out the speed just needs to be over 500 MPH.

To calculate for speed, I would need the following values from the currentGeo and subsequentIpAccess:

* Distance based on lat long for start and finish destinations
* StartTime
* EndTime

```
MPH = distance / (endtime - starttime)
1514851200 - 1514764800 = 86400 (24 hours)
2306.254145873932 / 24 = 96 MPH 
```
```
func MPH(distance float64, startTime, endTime int64) int {
	st := time.Unix(startTime, 0)
	et := time.Unix(endTime, 0)
	hrs := et.Sub(st).Hours()
	mph := distance / math.Abs(hrs)
	return int(mph)
}

```

## Summary

Thats it, I was solved for all my issues, the mph was off by quite a bit at least it seemed to be the case based on my understanding of the requirements.  Ultimately under the same conditions my prototype will produce the following result based on the calculations above and others:

```
{
  "currentGeo": {
    "lat": 38.9206,
    "lon": -76.8787,
    "radius": 50
  },
  "precedingIpAccess": {
    "ip": "24.242.71.20",
    "lat": 30.3773,
    "lon": -97.71,
    "radius": 5,
    "speed": 55,
    "timestamp": 1514678400
  },
  "subsequentIpAccess": {
    "ip": "91.207.175.104",
    "lat": 34.0549,
    "lon": -118.2578,
    "radius": 200,
    "speed": 96,
    "timestamp": 1514851200
  },
  "travelFromCurrentGeoSuspicious": false,
  "travelToCurrentGeoSuspicious": false
}
```