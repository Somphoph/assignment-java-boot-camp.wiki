# Summary

| Method | Url                              | Description               | Sample Valid Request Body      | Sample Valid Response Body                 | Attribute     |
|--------|----------------------------------|---------------------------|--------------------------------|--------------------------------------------|---------------|
| Get    | /api/products                    | Get all products          | -                              | [JSON](API#get-apiproducts)                | [Attribute]() |
| Get    | /api/products/{productId}        | Get products by ID        | -                              | [JSON](API#get-apiproductsproductid)       | -             |
| Get    | /api/products/{productId}/images | Get all images by product | -                              | [JSON](API#get-apiproductsproductidimages) | -             |
| Put    | /api/cart                        | Add product to cart       | [JSON](API#put-apicartrequest) | [JSON](API#put)                            | -             |
| Get    | /api/cart                        | Get cart data             | -                              | [JSON]()                                   | -             |
| Get    | /api/address                     | Get Address               | -                              | [JSON]()                                   | -             |
| Post   | /api/orders                      | Create order              | [JSON]()                       | [JSON]()                                   | -             |
| Get    | /api/orders/{orderId}            | Get Order by ID           | -                              | [JSON]()                                   | -             |
| Get    | /api/paymentTypes                | Get all payment type      | -                              | [JSON]()                                   | -             |



# GET /api/products

**Example Response**
```json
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
```json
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
# GET /api/products/{productId}/images

**Example Response**
```json
{
  "amount": 3,
  "images" :[
    {
      "thumbnail" : "/thumbnail/product/ptmb1.jpg",
      "image" : "/thumbnail/product/ptimg1.jpg"
    },
    {
      "thumbnail" : "/thumbnail/product/ptmb2.jpg",
      "image" : "/thumbnail/product/ptimg2.jpg"
    }
  ]
}
```
#PUT /api/cart

#### <a name="put-apicartrequest"></a>Example Request
```json
{
  "productId": 1,
  "amount": 1
}
```
**Example Response**
```json
{
  "message" : "success"
}
```
#GET /api/cart

**Example Response**
```json
{
  "products" : [
    {
      "productId": 1,
      "productName": "จอคอม AOC 24G2E 23.8\" IPS Gaming Monitor 144Hz",
      "amount" : 1,
      "price" : 6990,
      "total" : 13980
    }
  ]
}
```

#GET /api/address
**Example Response**

```json
[
  {
    "addressId" : 10,
    "address1": "999/333 หมู่บ้านเจริญจิต ซอยเจริญใจ",
    "address2" : "ถนนเจริญสุข แขวงรามอินทรา",
    "district" : "เขตคันนายาว",
    "postCode" : "10230",
    "default" : true
  }
]
```

#POST /api/orders
**Example Request**
```json
{
  "products": [
    {
      "productId": 1,
      "amount": 1
    }
  ],
  "addressId" : 10,
  "paymentTypeId" : 1
}
```
**Example Response**

```json
{
  "message": "success"
}
```
#GET /api/orders/{orderId}
**Example Resonse**
```json
{
  "orderNumber": "202202201500399876",
  "orderDate" : "20220220 16:50:30.500",
  "payDate" : "20220220 16:51:05.500",
  "total" : 16000,
  "grandTotal" : 17000
}
```