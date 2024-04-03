
![Giftify Schema (1)](https://github.com/ramonpbarros/giftify/assets/5157463/e5990fde-20a5-49a2-b5c3-dcbcdae91b60)

## Users

```
Table users {
  user_id int [pk, increment]
  username varchar
  email varchar
  password varchar
  img_url varchar
  createdAt datetime
  updatedAt datetime 
}
```

## Events
```
Table events {
  event_id int [pk, increment]
  user_id int [ref: > users.user_id]
  event_name varchar
  event_date datetime
  event_description text
  max_gift_cost decimal(10, 2)
  max_attendees int
  createdAt datetime
  updatedAt datetime
}
```

## Attendees
```
Table attendees {
  attendee_id int [pk, increment]
  user_id int [ref: > users.user_id]
  event_id int [ref: > events.event_id]
  createdAt datetime
  updatedAt datetime
}
```

## WishLists
```
Table wishlists {
  wishlist_id int [pk, increment]
  attendee_id int [ref: > attendees.attendee_id] 
  event_id int [ref: > events.event_id]
  occasion varchar
  createdAt datetime
  updatedAt datetime
}
```

## Products
```
Table products {
  product_id int [pk, increment]
  wishlist_id int [ref: > wishlists.wishlist_id]
  product_name varchar
  product_description text
  product_image_url varchar
  product_price decimal(10, 2)
  product_link varchar
  createdAt datetime
  updatedAt datetime
}
```