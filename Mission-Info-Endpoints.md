## MissionInfo (GET)

- Example call: http://localhost:5135/MissionInfo?missionName=DoubleTap&currentStageId=bob

<aside>
✍️ Input

</aside>

```txt
missionName=DoubleTap
currentStageId=bob
```

<aside>
🤖 Output

</aside>

```json
{"missionName":"DoubleTap","currentStageId":"bob"}
```

---

## Mission Info Initialization (POST)

- Example call: http://localhost:5135/MissionInfo
### Notes
- The stages are indexed based on increasing order of the missions (ex. 1st stage is index 0, 2nd stage is index 1, 3rd stage is index 2, etc.)

<aside>
✍️ Input

</aside>

```json
{
    "missionName": "Search Area Time",
    "stageName": "Initialize",
    "vehicleKeys": [
        {
            "vehicleName": "ERU",
            "target": {
			    "latitude": 1.0,
			    "longitude": 2.0
		    },
            "searchArea": [
		        {
			        "latitude": 5.0,
			        "longitude": 10.0
		        },
		        {
			        "latitude": 5.0,
			        "longitude": 10.0
		        }
	        ],
            "localIP": "1.1.1.1"
        },
        {
            "vehicleName": "FRA",
            "target": {
			    "latitude": 1.5,
			    "longitude": 3.0
		    },
            "searchArea": [
		        {
			        "latitude": 1.0,
			        "longitude": 2.0
		        },
		        {
			        "latitude": 1.0,
			        "longitude": 2.0
		        }
	        ],
            "localIP": "197.10.10.1"
        }
    ]
}
```

<aside>
🤖 Output

</aside>

```json
{
"message": "Posted MissionInfo",
"error": "",
"data": ""}
```