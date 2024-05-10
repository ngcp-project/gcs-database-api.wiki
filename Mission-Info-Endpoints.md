## MissionInfo (GET)

- Example call: http://localhost:5135/MissionInfo?missionName=DoubleTap&currentStageId=bob

<aside>
✍️ Input

</aside>

```json
N/A due to query string
```

<aside>
🤖 Output

</aside>

```json
{"missionName":"DoubleTap","currentStageId":"bob"}
```

---

## MissionInfo (POST)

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

```
Posted MissionInfo: HTTP Code 200
```