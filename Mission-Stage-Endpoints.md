## MissionStage(POST)

- Example call: http://localhost:5135/MissionStage

<aside>
✍️ Input

</aside>

```json
{
    "key": "testHello",
    "stageId": "bob",
    "stageName": "initialize",
    "stageStatus": "NOT_STARTED",
    "vehicleKeys": [
        {
            "target": {
                "latitude": 1.0,
                "longitude": 2.0
            },
            "searchArea": [
                {
                    "latitude": 6.0,
                    "longitude": 5.5
                }
            ],
            "localIP": "1.0.0.0"
        },
        {
            "target": {
                "latitude": 2.5,
                "longitude": 3.9
            },
            "searchArea": [
                {
                    "latitude": 9.0,
                    "longitude": 15.6
                }
            ],
            "localIP": "2.1.1.0"
        }
    ]
}
```

<aside>
🤖 Output

</aside>

```json
{"message":"Posted MissionStage","error":"","data":""}
```

---

## MissionStage (DELETE)

- Example call: http://localhost:5135/MissionStage

<aside>
✍️ Input

</aside>

```json
{
    "missionName": "Search Area Time",
    "stageName": "Initialize",
}
```

<aside>
🤖 Output

</aside>

```json
{
    "message": "Deleted MissionStage",
    "error": "",
    "data": ""
}
```

---