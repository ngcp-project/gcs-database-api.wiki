## EmergencyStop (POST)

- Example call: http://localhost:5135/EmergencyStop

<aside>
✍️ Input

</aside>

```json
{
	"Key": "ERU"
}
```

<aside>
🤖 Output

</aside>

```
"Vehicle Emergency Stopped": HTTP Code 200
```

---


## GetVehicleStatus (GET)

- Example call: http://localhost:5135/GetVehicleStatus

<aside>
✍️ Input

</aside>

```json
{
	"Key": "ERU"
}
```

<aside>
🤖 Output

</aside>

```
"In Use" | "Standby" | "Emergency Stopped" | "Invalid"
```
