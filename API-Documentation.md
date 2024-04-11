## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a user to be logged in.

* Request: Endpoints that require authentication

* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the user does not have the
correct role(s) or permission(s).

* Request: Endpoints that require proper authorization

* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the user's information.

* Require Authentication: false

* Request
  * Method: POST
  * URL: '/api/auth/signup'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "password",
      "img_url": "https://example.com/sample-img"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

* Error response: User already exists with the specified username or email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "Username is already in use",
        "email": "Email address is already in use"
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "password": "Password is required"
      }
    }
    ```

### Log In a User

Logs in a user with valid credentials and returns the user's information.

* Require Authentication: false

* Request
  * Method: POST
  * URL: '/api/auth/login'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Username or email is required",
        "password": "Password is required"
      }
    }
    ```

### Get the Current User

Returns the information about the user that is logged in.

* Require Authentication: false

* Request
  * Method: GET
  * URL: '/api/auth/current'
  * Body: none

* Successful Response when there is a logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

* Successful Response when there is no logged-in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log Out the Current User

Logs out the user.

* Require Authentication: true

* Request
  * Method: DELETE
  * URL: '/api/auth/logout'
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Success"
    }
    ```

## EVENTS

### Get all Events

Returns the Events.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/api/events'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Events": [
        {
          "id": 1,
          "user_id": 1,
          "event_name": "Secret Santa",
          "event_date": "12/24/2024",
          "event_description": "Join our Secret Santa event! Participants will anonymously exchange gifts, spreading holiday cheer and surprises. Get ready to share the joy of giving without revealing your identity. Let the festive fun begin!",
          "max_gift_cost": 50.00,
          "max_attendees": null,
          "private": true,
          "previewImage": "image url",
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get all Events joined or organized by the Current User

Returns all the groups.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/events/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Events": [
        {
          "id": 1,
          "user_id": 1,
          "event_name": "Secret Santa",
          "event_date": "12/24/2024",
          "event_description": "Join our Secret Santa event! Participants will anonymously exchange gifts, spreading holiday cheer and surprises. Get ready to share the joy of giving without revealing your identity. Let the festive fun begin!",
          "max_gift_cost": 50.00,
          "max_attendees": null,
          "private": true,
          "created_at": "2021-11-19 20:39:36",
          "updated_at": "2021-11-19 20:39:36"
        }
      ]
    }
    ```

### Get details of an Event specified by its id

Returns the details of an event specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/events/:eventId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "event_name": "Secret Santa",
      "event_date": "12/24/2024",
      "event_description": "Join our Secret Santa event! Participants will anonymously exchange gifts, spreading holiday cheer and surprises. Get ready to share the joy of giving without revealing your identity. Let the festive fun begin!",
      "max_gift_cost": 50.00,
      "max_attendees": null,
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36",
      "Attendees": [
        {
          "id": 1,
          "username": "John",
          "Wishlist": {
            "id": 1
          }
        },
        {
          "id": 2,
          "username": "Alice",
          "Wishlist": {
            "id": 2
          }
        }
      ],
      "Organizer": {
        "id": 1,
        "username": "John"
      }
    }
    ```

* Error response: Couldn't find a Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```

### Create Event for the Current User

Creates and returns the user's Event.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/api/events/current'
  * Body:

    ```json
    {
      "event_name": "Secret Buddy",
      "event_description": "Some description",
      "event_date": "12/23/2024",
      "private": true,
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "event_name": "Secret Buddy",
      "event_date": "12/23/2024",
      "event_description": "Some description",
      "max_gift_cost": null,
      "max_attendees": null,
      "private": true,
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "event_name": "Event Name is required",
        "event_description": "Event Descripition is required",
        "event_date": "Event Date is required",
        "private": "Private must be a boolean",
      }
    }
    ```

### Add an Image to a Event based on the Event's id

Create and return a new image for an event specified by id.

* Require Authentication: true
* Require proper authorization: Current User must be the organizer for the event
* Request
  * Method: POST
  * URL: /api/events/:eventId/images
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "url": "image url",
      "preview": true
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "url": "image url"
    }
    ```

* Error response: Couldn't find a Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```


### Edit the Current User's Event

* Require Authentication: true

* Request
  * Method: PUT
  * URL: '/api/events/:eventId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "event_name": "Updated Name",
      "event_date": "12/20/2024",
      "event_description": "Updated description",
      "max_gift_cost": 50.00,
      "max_attendees": 20
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "user_id": 1,
      "event_name": "Updated Name",
      "event_date": "12/20/2024",
      "event_description": "Updated description",
      "max_gift_cost": 50.00,
      "max_attendees": 20,
      "created_at": "2021-11-19 20:39:36",
      "updated_at": "2021-11-19 20:39:36"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "eventName": "Event name is required",
        "eventDescription": "Description is required"
      }
    }
    ```


* Error response: User does not currently have an Event
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```

### Delete the Current User's Event

Deletes the user's Event.

* Require Authentication: true

* Request
  * Method: DELETE
  * URL: '/api/events/:eventId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: User does not currently have an Event
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```

## ATTENDEES
### Get all Attendees of an Event specified by its id

Returns the attendees of an event specified by its id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/events/:eventId/attendees
  * Body: none

* Successful Response: If you ARE the organizer of the private event. Shows all attendees including those with a status false.
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Attendees": [
        {
          "id": 2,
          "firstName": "Clark",
          "lastName": "Adams",
          "status": true
        },
        {
          "id": 4,
          "firstName": "Jane",
          "lastName": "Doe",
          "status": true
        },
      ]
    }
    ```

* Successful Response: Shows all members of a public event.
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Attendees": [
        {
          "id": 2,
          "firstName": "Clark",
          "lastName": "Adams",
          "status": null
        }
      ]
    }
    ```

* Error response: Couldn't find an Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```

### Request to Attend an Event based on the Event's id

Request attendance for an event specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/events/:eventId/attendance
  * Headers:
    * Content-Type: application/json
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "userId": 2,
      "status": "pending"
    }
    ```

* Error response: Couldn't find an Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```

* Error response: Current User already has a pending attendance
  for the event
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Attendance has already been requested"
    }
    ```

* Error response: Current User is already an accepted attendee of the event
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User is already an attendee of the event"
    }
    ```

* Error response: Event has too many attendees
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Too many attendees in this event"
    }
    ```

### Change the status of an attendance for an event specified by id

Change the status of an attendance for an event specified by id.

* Require Authentication: true
* Require proper authorization: Current User must already be the organizer or
  have a attending the event with the status of "co-host"
* Request
  * Method: PUT
  * URL: /api/events/:eventId/attendance
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "userId": 2,
      "status": "attending"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "eventId": 1,
      "userId": 2,
      "status": "attending"
    }
    ```

* Error response: Couldn't find an Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```

* Error response: If changing the attendance status to false.
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Cannot change an attendance status to false."
    }
    ```

* Error response: If attendance does not exist
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Attendance between the user and the event does not exist"
    }
    ```

### Delete attendance to an event specified by id

Delete an attendance to an event specified by id.

* Require Authentication: true
* Require proper authorization: Current User must be the organizer of the event, or the user whose attendance is being deleted
* Request
  * Method: DELETE
  * URL: /api/events/:eventId/attendance/:userId
  * Headers:
    * Content-Type: application/json
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted attendance from event"
    }
    ```

* Error response: Couldn't find an Event with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Event couldn't be found"
    }
    ```

* Error response: Attendance does not exist for this User
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Attendance does not exist for this User"
    }
    ```

* Error response: Only the User or organizer may delete an Attendance
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Only the User or organizer may delete an Attendance"
    }
    ```


## WISHLISTS

### Get all Wishlists from current user

Returns all wishlists.

* Require Authentication: true

* Request
  * Method: GET
  * URL: /api/wishlists
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Wishlists": [
        {
          "wishlist_id": 1,
          "attendee_id": 1,
          "event_id": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"

        },
        {
          "wishlist_id": 2,
          "attendee_id": 2,
          "event_id": 1,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"

        }
      ]
    }
    ```

### Get a Wishlist by ID

Returns the details of a wishlist specified by its ID.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/wishlists/:wishlistId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "wishlist_id": 1,
      "attendee_id": 1,
      "event_id": 1,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```
* Error response: Couldn't find a Wishlist with the specified ID
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Wishlist couldn't be found"
    }
    ```

### Create a Wishlist

Creates and returns a new wishlist.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/wishlists
  * Body:
    ```json
    {
      "attendee_id": 1,
      "event_id": 1
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "wishlist_id": 3,
      "attendee_id": 1,
      "event_id": 1,
      "createdAt": "2024-04-04 12:00:00",
      "updatedAt": "2024-04-04 12:00:00"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "attendee_id": "Attendee ID is required",
        "event_id": "Event ID is required"
      }
    }
    ```

### Update a Wishlist

Updates the details of a wishlist.

* Require Authentication: true

* Request
  * Method: PUT
  * URL: /api/wishlists/:wishlistId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "attendee_id": 2,
      "event_id": 1
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "wishlist_id": 3,
      "attendee_id": 2,
      "event_id": 1,
      "createdAt": "2024-04-04 12:00:00",
      "updatedAt": "2024-04-04 12:05:00"
    }
    ```

* Error response: Couldn't find a Wishlist with the specified ID
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Wishlist couldn't be found"
    }
    ```

### Delete a Wishlist

Deletes(reset) a wishlist.

* Require Authentication: true
* Request
  * Method: DELETE
  * URL: /api/wishlists/:wishlistId
  * Headers:
    * Content-Type: application/json
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Wishlist with the specified ID
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Wishlist couldn't be found"
    }
    ```

## PRODUCTS
#### Get all Products in a Wishlist

Returns all products in a specific wishlist.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/api/wishlists/:wishlistId/products'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Products": [
        {
          "product_id": 1,
          "wishlist_id": 1,
          "product_name": "Gift Card",
          "product_description": "Amazon Gift Card",
          "product_image_url": "image url",
          "product_price": 25.00,
          "product_link": "https://www.amazon.com/gift-card",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        },
        {
          "product_id": 2,
          "wishlist_id": 1,
          "product_name": "Coffee Mug",
          "product_description": "Funny Coffee Mug",
          "product_image_url": "image url",
          "product_price": 10.00,
          "product_link": "https://www.example.com/coffee-mug",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36"
        }
      ]
    }
    ```
#### Get a Product by ID

Returns the details of a product specified by its ID.

* Require Authentication: true

* Request
  * Method: GET
  * URL: '/api/wishlists/:wishlistId/products/:productId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "product_id": 1,
      "wishlist_id": 1,
      "product_name": "Gift Card",
      "product_description": "Amazon Gift Card",
      "product_image_url": "image url",
      "product_price": 25.00,
      "product_link": "https://www.amazon.com/gift-card",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error response: Couldn't find a Product with the specified ID
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found"
    }
    ```
#### Create a Product in a Wishlist

Creates and returns a new product in a wishlist.

* Require Authentication: true

* Request
  * Method: POST
  * URL: '/api/wishlists/:wishlistId/products'
  * Body:

    ```json
    {
      "product_name": "Laptop",
      "product_description": "MacBook Pro",
      "product_image_url": "image url",
      "product_price": 1500.00,
      "product_link": "https://www.apple.com/macbook-pro"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "product_id": 3,
      "wishlist_id": 1,
      "product_name": "Laptop",
      "product_description": "MacBook Pro",
      "product_image_url": "image url",
      "product_price": 1500.00,
      "product_link": "https://www.apple.com/macbook-pro",
      "createdAt": "2024-04-04 12:00:00",
      "updatedAt": "2024-04-04 12:00:00"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "product_name": "Product Name is required",
        "product_price": "Product Price is required"
      }
    }
    ```

#### Update a Product in a Wishlist

Updates the details of a product in a wishlist.

* Require Authentication: true

* Request
  * Method: PUT
  * URL: '/api/wishlists/:wishlistId/products/:productId'
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "product_name": "Updated Laptop",
      "product_description": "Updated MacBook Pro",
      "product_image_url": "updated image url",
      "product_price": 1600.00,
      "product_link": "https://www.apple.com/updated-macbook-pro"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "product_id": 3,
      "wishlist_id": 1,
      "product_name": "Updated Laptop",
      "product_description": "Updated MacBook Pro",
      "product_image_url": "updated image url",
      "product_price": 1600.00,
      "product_link": "https://www.apple.com/updated-macbook-pro",
      "createdAt": "2024-04-04 12:00:00",
      "updatedAt": "2024-04-04 12:05:00"
    }
    ```

* Error response: Couldn't find a Product with the specified ID
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found"
    }
    ```

#### Delete a Product from a Wishlist

Deletes a product from a wishlist.

* Require Authentication: true

* Request
  * Method: DELETE
  * URL: '/api/wishlists/:wishlistId/products/:productId'
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Product with the specified ID
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Product couldn't be found"
    }
    ```

