## vehicleData (GET)

- Example call: http://localhost:5135/vehicleData

<aside>
✍️ Input

</aside>

```json
{
	"key": "vehicleName"
}
```

<aside>
🤖 Output (data property)

</aside>

```json
{
	"vehicleName": "ERU",
	"target": {
		"latitude": 1.0,
		"longitude": 2.0
	},
	"SearchArea": [
		{
			"latitude": 1.0,
			"longitude": 2.0
		},
		{
			"latitude": 1.0,
			"longitude": 2.0
		}
	],
	"localIP": 12315351,
	"isManual": true
}
```

---

## vehicleData (POST)

- Example call: http://localhost:5135/vehicleData

<aside>
✍️ Input

</aside>

```json
{
	"vehicleName": "ERU",
	"target": {
		"latitude": 1.0,
		"longitude": 2.0
	},
	"SearchArea": [
		{
			"latitude": 1.0,
			"longitude": 2.0
		},
		{
			"latitude": 1.0,
			"longitude": 2.0
		}
	],
	"localIP": "123.123.123",
	"isManual": true
}
```

<aside>
🤖 Output

</aside>

```json
"Data has been saved": HTTP Code 200
```

---