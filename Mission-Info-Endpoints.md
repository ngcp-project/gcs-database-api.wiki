## MissionInfo (GET)

- Example call: http://localhost:5135/MissionInfo

<aside>
✍️ Input

</aside>

```json
{
    "missionName": "DoubleTap"
}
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

```json
Posted MissionInfo: HTTP Code 200
```