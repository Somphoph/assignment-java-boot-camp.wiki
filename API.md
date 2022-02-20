### APIs

| Method | Url                              | Description               | Sample Valid Request Body | Sample Valid Response Body      | Attribute     |
|--------|----------------------------------|---------------------------|---------------------------|---------------------------------|---------------|
| Get    | /api/products                    | Get all products          | -                         | [JSON](Products#ex-resp)        | [Attribute]() |
| Get    | /api/products/{productId}        | Get products by ID        | -                         | [JSON](Products#ex-resp-single) | -             |
| Get    | /api/products/{productId}/images | Get all images by product | -                         | [JSON]()                        | -             |
| Put    | /api/cart                        | Add product to cart       | [JSON]()                  | [JSON]()                        | -             |
| Get    | /api/cart                        | Get cart data             | -                         | [JSON]()                        | -             |
| Post   | /api/orders                      | Create order              | [JSON]()                  | [JSON]()                        | -             |
| Get    | /api/address                     | Get Address               | -                         | [JSON]()                        | [Attribute]() |
| Get    | /api/orders/{orderId}            | Get Order by ID           | -                         | [JSON]()                        | -             |
| Get    | /api/paymentTypes                | Get all payment type      | -                         | [JSON]()                        | -             |