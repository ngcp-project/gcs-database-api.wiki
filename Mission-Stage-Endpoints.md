## MissionStage (GET)

- Example call: http://localhost:5135/MissionStage?stageId=bob

<aside>
✍️ Input

</aside>

```
stageId=bob
```

<aside>
🤖 Output (data property)

</aside>

```json
{"message":"","error":"","data":"{\u0022key\u0022:\u0022testHello\u0022,\u0022stageId\u0022:\u0022bob\u0022,\u0022stageName\u0022:\u0022initialize\u0022,\u0022stageStatus\u0022:0,\u0022vehicleKeys\u0022:[{\u0022vehicleName\u0022:null,\u0022IsManual\u0022:true,\u0022Target\u0022:{\u0022latitude\u0022:1,\u0022longitude\u0022:2},\u0022SearchArea\u0022:[{\u0022latitude\u0022:6,\u0022longitude\u0022:5.5}],\u0022localIP\u0022:\u00221.0.0.0\u0022},{\u0022vehicleName\u0022:null,\u0022IsManual\u0022:true,\u0022Target\u0022:{\u0022latitude\u0022:2.5,\u0022longitude\u0022:3.9},\u0022SearchArea\u0022:[{\u0022latitude\u0022:9,\u0022longitude\u0022:15.6}],\u0022localIP\u0022:\u00222.1.1.0\u0022}]}"}
```

---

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