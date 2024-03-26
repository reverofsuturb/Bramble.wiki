## Schema
![image](https://github.com/reverofsuturb/Bramble/assets/123116188/98cc0b5c-2783-4753-9326-8365e2659add)

## Relationships
 - Ref: users.id > reviews.user_id = _user has many reviews_
 - Ref: users.id > products.user_id = _user has many products_

 - Ref: shops.user_id > users.id = _shops has many users_
 - Ref: shops.items < products.id = _shops has many products_
 - Ref: shops.featured < products.id = _shops has many products_
 - Ref: shops.category_id < categories.id = _shops has many categories_
 - Ref: shops.id < shop_images.shop_id = _shops has many shopimages_

 - Ref: products.id < reviews.product_id  = _reviews has one products_
 - Ref: products.category_id > categories.id = _products has many categories_
 - Ref: products.id < product_images.product_id = _products has many productimages_

 - Ref: reviews.product_id < products.id = _review has one product / product has many reviews_
 - Ref: reviews.store_id < shops.id = _review has one store / store has many reviews_

 - Ref: categories.id < category_images.category_id = _categories has many categoryimages_




## Link [DB Diagram](https://dbdiagram.io/d/Bramble-DB-6602e9e7ae072629ce0210e9)