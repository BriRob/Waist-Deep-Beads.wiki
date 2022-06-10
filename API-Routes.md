## Waistbead Posts

All
* /api/waistbeads/

One
* /api/waistbeads/<int:bead_id>

Create by current user, POST
* /api/waistbeads/<int:user_id>/new

Edit, PUT
* /api/waistbeads/<int:bead_id>/edit

Delete, DELETE
* /api/waistbeads/<int:bead_id>/delete

## Reviews

All for one wb, GET
* /api/reviews/<int:bead_id>

Create review for one wb with current user, POST
* /api/reviews/<int:bead_id>/<int:auth_id>/new

Edit, PUT
* /api/reviews/<int:rev_id>/edit

Delete, DELETE
* /api/reviews/<int:rev_id>/delete
