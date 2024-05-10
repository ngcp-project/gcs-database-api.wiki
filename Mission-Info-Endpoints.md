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

<aside>
✍️ Input

</aside>

```json
{
    "missionName": "DoubleTap",
    "currentStageId": "bob"
}
```

<aside>
🤖 Output

</aside>

```json
{"message":"Posted MissionInfo","error":"","data":""}
```