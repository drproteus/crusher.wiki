Welcome to the crusher wiki!

```graphql
query {
  invoices {
    id,
    dueDate,
    state,
    initialBalance,
    paidBalance,
    credits {
      id,
      amount,
      memo
    }
		job {
      vessel {
        client {
          id,
          company
        }
        name,
        metadata
      }
    }
    transportation {
      id,
      serviceDate,
      price,
      quantity,
      sku {
        metadata,
        units
      }
    },
    staff {
      id,
      serviceDate,
      price,
      quantity,
      sku {
        metadata,
        units
      }
    }
  }
}
```
--> 
```json
{
  "data": {
    "invoices": [
      {
        "id": "1",
        "dueDate": null,
        "state": "A_0",
        "initialBalance": 2,
        "paidBalance": 0,
        "credits": [],
        "job": {
          "vessel": {
            "client": {
              "id": "1",
              "company": "Starfleet"
            },
            "name": "Enterprise",
            "metadata": "{\"description\": \"foo\"}"
          }
        },
        "transportation": [
          {
            "id": "1",
            "serviceDate": "2020-12-17T16:48:29.111561+00:00",
            "price": 1,
            "quantity": 1,
            "sku": {
              "metadata": "{\"type\": \"transport\", \"vendor\": \"UBER\"}",
              "units": "mile"
            }
          }
        ],
        "staff": [
          {
            "id": "2",
            "serviceDate": "2020-12-17T16:48:29.112486+00:00",
            "price": 1,
            "quantity": 1,
            "sku": {
              "metadata": "{\"type\": \"staff\", \"first_name\": \"Leonard\", \"last_name\": \"McCoy\"}",
              "units": "hour"
            }
          }
        ]
      }
    ]
  }
}
```