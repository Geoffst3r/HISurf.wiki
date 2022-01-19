## `/api/surfboards/`
### Surfboards

* `GET /api/surfboards` - Get all Surfboard Listings
* `POST /api/surfboards` - Create new Surfboard Listing

## `/api/surfboards/:surfboardId`
### Individual Surfboard Listings 

* `GET /api/surfboards/:surfboardId` - Access an individual surfboard listing
* `PUT /api/surfboards/:surfboardId` - Update info of surfboard listing
* `DELETE /api/surfboards/:surfboardId` - Delete surfboard listing and all associated rental requests

## `/api/rentals/:surfboardId/`

* `GET /api/rentals/:surfboardId/` - Get all rental requests
* `POST /api/rentals/:surfboardId/` - Create new rental request

## `/api/rentals/:surfboardId/:rentalId/`
### Individual Channel

* `PUT /api/rentals/:surfboardId/:rentalId/` - Update date of rental request
* `DELETE api/rentals/:surfboardId/:rentalId/` - Delete rental request