## Overview
Coffee-shop API is a JSON-based API that can be used to search a list of products and receipts from your coffee shop.



## Common Components

### Common Request Header
content-type: application/json


### Status Code
| Status Code | Meaning | Description  |
|---|---|---|
| 200 | OK | Request Successfully granted. |
| 201 | Created | Request successfully granted, a new product/receipt were created. |
| 400 | Bad Request | Request failed. |
| 404 | Not Found | The data could not be obtained. |
| 500 | Internal Server Error | Your request could not be processed due to an internal server problem. |


## Coffee-shop API

### Coffee-shop receipts
* Request: GET /api/Coffee-shop/sales-receipts
* Header: 
content-type: application/json


* Response: status code 200
* Body
```
{
  "sales_receipts": [
    {
      "transaction_id": 7,
      "transaction_date": 2019-04-01,
      "transaction_time": 12:04:43,
      "sales_outlet_id": 3,
      "staff_id": 12,
      "customer_id": 558,
      "instore_yn": "N",
      "order_name": 1,
      "line_item_id": 1,
      "product_id": 52,
      "quantity": 1,
      "line_item_amount": 2.50,
      "unit_price": 2.50,
      "promo_item_yn": "N",
    },
    ...
    ]
}
```

* Example Response:
```
{ 
  "sales_receipts": [
    {
      "transaction_id" = Integer,
      "transaction_date" = String,
      "transaction_time" = String,
      "sales_outlet_id" = Integer,
      "staff_id" = Integer,
      "customer_id" = Integer,
      "instore_yn" = String,
      "order_name" = Integer,
      "line_item_id" = Integer,
      "product_id" = Integer,
      "quantity" = Integer,
      "line_item_amount" = Float,
      "unit_price" = Float,
      "promo_item_yn" = String
    }
  ]
}
```

### Get receipts by id

* Request: 
GET /api/Coffee-shop/sales_receipts/id/{id}

* Parameter: id (integer): identifier number of receipts.
* Response: status code 200
* Body
```
{
  "sales_receipts": 
    {
      "transaction_id": 7,
      "transaction_date": 2019-04-01,
      "transaction_time": 12:04:43,
      "sales_outlet_id": 3,
      "staff_id": 12,
      "customer_id": 558,
      "instore_yn": "N",
      "order_name": 1,
      "line_item_id": 1,
      "product_id": 52,
      "quantity": 1,
      "line_item_amount": 2.50,
      "unit_price": 2.50,
      "promo_item_yn": "N",
    }
}
```
* Example Response:
```
{ 
  "sales_receipts": [
    {
      "transaction_id" = Integer,
      "transaction_date" = String,
      "transaction_time" = String,
      "sales_outlet_id" = Integer,
      "staff_id" = Integer,
      "customer_id" = Integer,
      "instore_yn" = String,
      "order_name" = Integer,
      "line_item_id" = Integer,
      "product_id" = Integer,
      "quantity" = Integer,
      "line_item_amount" = Float,
      "unit_price" = Float,
      "promo_item_yn" = String
    }
  ]
}
```

### Get receipts by order name

* Request: 
GET /api/Coffee-shop/sales_receipts/order_name/{order_name}

* Parameter: order_name (Integer): name of the order.
* Response: status code 200
* Body
```
{
  "sales_receipts": 
    {
      "transaction_id": 7,
      "transaction_date": 2019-04-01,
      "transaction_time": 12:04:43,
      "sales_outlet_id": 3,
      "staff_id": 12,
      "customer_id": 558,
      "instore_yn": "N",
      "order_name": 1,
      "line_item_id": 1,
      "product_id": 52,
      "quantity": 1,
      "line_item_amount": 2.50,
      "unit_price": 2.50,
      "promo_item_yn": "N",
    }
}
```
* Example Response:
```
{ 
  "sales_receipts": [
    {
      "transaction_id" = Integer,
      "transaction_date" = String,
      "transaction_time" = String,
      "sales_outlet_id" = Integer,
      "staff_id" = Integer,
      "customer_id" = Integer,
      "instore_yn" = String,
      "order_name" = Integer,
      "line_item_id" = Integer,
      "product_id" = Integer,
      "quantity" = Integer,
      "line_item_amount" = Float,
      "unit_price" = Float,
      "promo_item_yn" = String
    }
  ]
}
```

### Add sales receipt
* Request: POST /api/Coffee-shop/add_sales_receipt
* Parameter:
```
transaction_id (Integer): identifier id of the receipt.
transaction_date (Text): identifier date of the receipt.
transaction_time (Text): identifier time of the receipt.
sales_outlet_id (Integer): identifier outlet id of the receipt.
staff_id (Integer): identifier staff id of the receipt.
customer_id (Integer): identifier customer id of the receipt.
instore_yn (Text): check if the customer order a take-home or in-store.
order_name (Integer): identifier id of the order name of the receipt.
line_item_id (Integer): identifier id of the line item of the receipt.
product_id (Integer): identifier id of the product of the receipt.
quantity (Integer): quantity of the ordered product.
line_item_amount (Float): amount of the ingredients using in that product.
unit_price (Float): price of the transaction in the receipt.
promo_item_yn (Text): check if the ordered product contains the promotion item.
```
* Response: status code 201
* Body
```
{"message": "Successfully added."}
```
* Example Response:
```
{"message": "String"}
```

### Update sales receipt quantity 
* Request: PUT /api/Coffee-shop/sales_receipts
* Parameter:
```
quantity (Integer): quantity of the ordered product receipt.
```
* Response: status code 201
* Body
```
{"message": "Update Successfully."}
```
* Example Response:
```
{"message": "String"}
```

### Delete sales receipt 
* Request: DELETE /api/Coffee-shop/sales_receipt/id/{id}
* Parameter:
```
id (Integer): identifier id of the sales receipt.
```
* Response: status code 201
* Body
```
{"message": "Delete Successfully."}
```
* Example Response:
```
{"message": "String"}
```