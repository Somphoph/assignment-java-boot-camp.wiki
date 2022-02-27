# Summary

| Method | Url                              | Description               | Sample Valid Request Body  | Sample Valid Response Body                 | Attribute                                  |
|--------|----------------------------------|---------------------------|----------------------------|--------------------------------------------|--------------------------------------------|
| Get    | /api/products                    | Get all products          | -                          | [JSON](API#get-apiproducts)                | [Attribute](API#get-apiproducts-attribute) |
| Get    | /api/products/{productId}        | Get products by ID        | -                          | [JSON](API#get-apiproductsproductid)       | -                                          |
| Get    | /api/products/{productId}/images | Get all images by product | -                          | [JSON](API#get-apiproductsproductidimages) | -                                          |
| Post   | /api/users/{userId}/cart         | Add product to cart       | [JSON](API#put-apicart)    | [JSON](API#put-apicart)                    | -                                          |
| Get    | /api/users/{userId}/cart         | Get cart data             | -                          | [JSON](API#get-apicart)                    | -                                          |
| Get    | /api/users/{userId}/address      | Get Address               | -                          | [JSON](API#get-apiaddress)                 | -                                          |
| Post   | /api/orders                      | Create order              | [JSON](API#post-apiorders) | [JSON](API#post-apiorders)                 | -                                          |
| Get    | /api/orders/{orderId}            | Get Order by ID           | -                          | [JSON](API#get-apiordersorderid)           | -                                          |
| Get    | /api/payment-types               | Get all payment type      | -                          | [JSON](API#get-apipayment-types)           | -                                          |

# GET /api/products

**Example Response**

* HTTP Code 200

```json
[
  {
    "productId": 1,
    "productName": "จอคอม AOC 24G2E 23.8\" IPS Gaming Monitor 144Hz",
    "normalPrice": 7190,
    "price": 6990,
    "discount": 200,
    "percDiscount": 2,
    "lastPromoDate": "2022-07-01",
    "star": 3,
    "brand": "AOC",
    "thumbnail": "/thumbnail/product/ptmb1.jpg"
  },
  {
    "productId": 2,
    "productName": "จอคอม Dell Alienware 25 AW2521H 24.5\" IPS Gaming Monitor 360Hz",
    "price": 28990,
    "star": 3,
    "brand": "Dell",
    "thumbnail": "/thumbnail/product/ptmb2.jpg"
  }
]
```

## GET /api/products Attribute

| Attribute Name | Description                 | Required | Example                                 |
|----------------|-----------------------------|----------|-----------------------------------------|
| keyword        | Keyword for search product  | no       | **GET /api/products?keyword={keyword}** |

# GET /api/products/{productId}

**Example Response**

* HTTP Code 200

```json
{
  "productId": 1,
  "productName": "จอคอม AOC 24G2E 23.8\" IPS Gaming Monitor 144Hz",
  "normalPrice": 7190,
  "price": 6990,
  "discount": 200,
  "percDiscount": 2,
  "lastPromoDate": "2022-07-01",
  "star": 3,
  "brand": "AOC"
}
```

# GET /api/products/{productId}/images

**Example Response**

* HTTP Code 200

```json
{
  "amount": 3,
  "images": [
    {
      "thumbnail": "/thumbnail/product/ptmb1.jpg",
      "image": "/image/product/ptimg1.jpg"
    },
    {
      "thumbnail": "/thumbnail/product/ptmb2.jpg",
      "image": "image/product/ptimg2.jpg"
    }
  ]
}
```

# POST /api/users/{userId}/cart

**Example Request**

```json
{
  "productId": 1,
  "amount": 1
}
```

**Example Response**

* HTTP Code 200

```json
{
  "message": "success"
}
```

# GET /api/users/{userId}/cart

**Example Response**

* HTTP Code 200

```json
{
  "items": [
    {
      "productId": 1,
      "productName": "จอคอม AOC 24G2E 23.8\" IPS Gaming Monitor 144Hz",
      "amount": 1,
      "price": 6990,
      "discount": 0,
      "normalPrice": 6990,
      "total": 13980
    }
  ],
  "totalAmount": 1,
  "totalPrice": 6990,
  "totalDiscount": 0,
  "totalNormalPrice": 6990
}
```

# GET /api/users/{userId}/address

**Example Response**

* HTTP Code 200

```json
[
  {
    "addressId": 10,
    "address1": "999/333 หมู่บ้านเจริญจิต ซอยเจริญใจ",
    "address2": "ถนนเจริญสุข แขวงรามอินทรา",
    "district": "เขตคันนายาว",
    "postCode": "10230",
    "default": true
  }
]
```

# POST /api/orders

**Example Request**

```json
{
  "products": [
    {
      "productId": 1,
      "amount": 1
    }
  ],
  "addressId": 10,
  "paymentTypeId": 1
}
```

**Example Response**

* HTTP Code 200

```json
{
  "message": "success"
}
```

# GET /api/orders/{orderId}

**Example Response**

* HTTP Code 200

```json
{
  "orderNumber": "202202201500399876",
  "orderDate": "20220220 16:50:30.500",
  "payDate": "20220220 16:51:05.500",
  "total": 16000,
  "grandTotal": 17000
}
```

# GET /api/payment-types

**Example Response**

* HTTP Code 200

```json
[
  {
    "paymentTypeId": 1,
    "paymentTypeName": "Debit/Credit Card"
  },
  {
    "paymentTypeId": 2,
    "paymentTypeName": "ชำระเงินปลายทาง"
  },
  {
    "paymentTypeId": 3,
    "paymentTypeName": "ชำระเงินผ่านเคาน์เตอร์"
  }
]
```