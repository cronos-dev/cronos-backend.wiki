GET http://localhost:8080/cronos/order/history?userId=1

POST http://localhost:8080/cronos/order/add
```
{
	"orderId": 5,
	"notes": "testNotes",
	"orderItems": [{
		"itemId": 1,
                "notes": "notes"
	}]
}
```

POST http://localhost:8080/cronos/order/start
```
{
	"restaurantId": 1,
	"tableId": 2,
	"userId": 3,
	"type": "DINE_IN",
	"orderItems": [{
		"itemId": 1,
                "notes": "notes"
	}]
}
```

GET http://localhost:8080/cronos/item?restaurantId=1&type=BEVERAGE&type=MAIN&enabled=false

POST http://localhost:8080/cronos/order/close
```
{
	"orderId": 5,
	"token": "testToken"
}
```


GET http://localhost:8080/cronos/order/{id}