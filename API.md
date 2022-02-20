
| Method | Url                              | Description               | Sample Valid Request Body | Sample Valid Response Body                | Attribute     |
|--------|----------------------------------|---------------------------|---------------------------|-------------------------------------------|---------------|
| Get    | /api/products                    | Get all products          | -                         | [JSON](Products#get-apiproducts)                  | [Attribute]() |
| Get    | /api/products/{productId}        | Get products by ID        | -                         | [JSON](Products#get-apiproductsproductid) | -             |
| Get    | /api/products/{productId}/images | Get all images by product | -                         | [JSON]()                                  | -             |
| Put    | /api/cart                        | Add product to cart       | [JSON]()                  | [JSON]()                                  | -             |
| Get    | /api/cart                        | Get cart data             | -                         | [JSON]()                                  | -             |
| Post   | /api/orders                      | Create order              | [JSON]()                  | [JSON]()                                  | -             |
| Get    | /api/address                     | Get Address               | -                         | [JSON]()                                  | [Attribute]() |
| Get    | /api/orders/{orderId}            | Get Order by ID           | -                         | [JSON]()                                  | -             |
| Get    | /api/paymentTypes                | Get all payment type      | -                         | [JSON]()                                  | -             |



# GET /api/products

**Example Response**
```
[
    {
        "productId" : 1,
        "productName" : "จอคอม AOC 24G2E 23.8\" IPS Gaming Monitor 144Hz",
        "normalPrice": 7190,
        "price": 6990,
        "discount": 200,
        "percDiscount": 2,
        "lastPromoDate": "2022-07-01",
        "star":3,
        "brand": "AOC"
    },
    {
        "productId" : 2,
        "productName" : "จอคอม Dell Alienware 25 AW2521H 24.5\" IPS Gaming Monitor 360Hz",
        "price": 28990,
        "star":3,
        "brand": "Dell"
    }
]
```

# GET /api/products/{productId}

**Example Response**
```
{
    "productId" : 1,
    "productName" : "จอคอม AOC 24G2E 23.8\" IPS Gaming Monitor 144Hz",
    "normalPrice": 7190,
    "price": 6990,
    "discount": 200,
    "percDiscount": 2,
    "lastPromoDate": "2022-07-01",
    "star":3,
    "brand": "AOC"
}
```