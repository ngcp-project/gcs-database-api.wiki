## zones/in (GET)

- Example call: http://localhost:5135/zones/in

<aside>
🤖 Output — Stringified JSON

</aside>

```json
[
    "{\"name\":\"TestZone\",\"keepIn\":true,\"shapeType\":\"polygon\",\"zoneShapeType\":0,\"coordinates\":[{\"latitude\":1,\"longitude\":1},{\"latitude\":1.9,\"longitude\":2.5}]}",
    "{\"name\":\"TestZone2\",\"keepIn\":true,\"shapeType\":\"polygon\",\"zoneShapeType\":0,\"coordinates\":[{\"latitude\":1.5,\"longitude\":1.6},{\"latitude\":1.1,\"longitude\":2.55}]}"
]
```

---

## zones/out (GET)

- Example call: http://localhost:5135/zones/out

<aside>
🤖 Output — Stringified JSON

</aside>

```json
[
    "{\"name\":\"TestZone\",\"keepIn\":true,\"shapeType\":\"polygon\",\"zoneShapeType\":0,\"coordinates\":[{\"latitude\":1,\"longitude\":1},{\"latitude\":1.9,\"longitude\":2.5}]}",
    "{\"name\":\"TestZone2\",\"keepIn\":true,\"shapeType\":\"polygon\",\"zoneShapeType\":0,\"coordinates\":[{\"latitude\":1.5,\"longitude\":1.6},{\"latitude\":1.1,\"longitude\":2.55}]}"
]
```

---

## zones/in (POST)

- Example call: http://localhost:5135/zones/in

<aside>
✍️ Input

</aside>

```json
{
	"name": "bob",
	"shapeType": "polygon" | "circle",
	"coordinates": [
		{
			"latitude": 1.0,
			"longitude": 2.0,
		},
		{
			"latitude": 2.5,
			"longitude": 1.69,
		}
	]
}
```

<aside>
🤖 Output

</aside>

```json
"Posted keepIn zone successfully.": HTTP Code 200
```

---

## zones/out (POST)

- Example call: http://localhost:5135/zones/out

<aside>
✍️ Input

</aside>

```json
{
	"name": "bob",
	"shapeType": "polygon" | "circle",
	"coordinates": [
		{
			"latitude": 1.0,
			"longitude": 2.0,
		},
		{
			"latitude": 2.5,
			"longitude": 1.69,
		}
	]
}
```

<aside>
🤖 Output

</aside>

```json
"Posted keepOut zone successfully.": HTTP Code 200
```

---