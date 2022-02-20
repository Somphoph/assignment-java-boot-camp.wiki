# GET /api/products

**<a name="ex-resp"></a>Example Response**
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

**<a name="ex-resp-single"></a>Example Response**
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

