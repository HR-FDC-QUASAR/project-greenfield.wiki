# Overview
*  Image gallery 
*  Product information
*  Style selector
*  Add to cart

## API
### Get Product information
`GET /products/:product_id`
### Get Product styles
`GET /products/:product_id/styles`
### Add product to cart
`POST /cart/`
* user_token    - int
* sku_id        - int

## States
### Initial State
* product - empty object
* styles - empty array
* currentStyle - empty object
* photos - empty array
* currentPhoto - empty object
### On load
* product - fetched product (Current Product)
* styles - fetched styles
* currentStyle - style with `"default":1` from styles (Current Style)
* photos - photos from currentStyle
* currentPhoto - first obj in photos array
### On style select
* product - fetched product (Current Product)
* styles - fetched styles
* currentStyle - style with style_id = selected style style_id from styles (Current Style)
* photos - photos from currentStyle
* currentPhoto - first obj in photos array

## Data
### Current Product
* id
* name
* slogan
* description
* category
* default_price
* features
  * feature
  * value
### Current Style
An array of objects
Per 'product_id'
* style_id
* name
* orginal_price
* sale_price
* default - bool
* photos - array of objects
  * thumbnail_url
  * url
* skus - object