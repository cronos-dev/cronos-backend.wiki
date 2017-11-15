GET http://localhost:8080/cronos/item?restaurantId=1&type=BEVERAGE&type=MAIN&enabled=false

GET http://localhost:8080/cronos/item/{id}

POST http://localhost:8080/cronos/item
```
{
	"name": "Tahu Sumedang",
        "price": 10,50,
	"restaurantId": 5,
        "type": "MAIN,
	"enabled": true,
        "description": "Enak"
}
```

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

POST http://localhost:8080/cronos/order/close
```
{
	"orderId": 5,
	"token": "testToken"
}
```


GET http://localhost:8080/cronos/order/{id}

GET http://localhost:8080/cronos/restaurant/{id}

POST http://localhost:8080/cronos/restaurant
```
{
	"name": "Bumbu Desa"
}
```

GET http://localhost:8080/cronos/user/{id}

POST http://localhost:8080/cronos/user
```
{
	"firstName": "Michael",
	"lastName": "Jordan",
	"email": "anakdesa@yahoo.com",
	"gender": "FEMALE",
	"token": "",
}
```