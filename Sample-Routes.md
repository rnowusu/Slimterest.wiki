Routes
Front End

/login
/signup
/feed      => pins linked to interests
/users/:userId.  => user profile
/boards/new    => create board
/boards/show
/boards/:boardId/pins/new => new pin
/boards/:boardId/pins/edit => edit pin
/boards/:boardId/pins/show.  <= ammend

Backend

Boards
Get /api.boards    => return boards filtered by interest
Get /api/boards/id  => returns single board
Post /api/boards  => makes board
Patch /api/boards/id    => edit board
Delete /api/

Pin
Get /api/boards/id/pins 	-get pins in board
Get /api/boards/id
post /api/boards/:id/pins -create pin
patch /api/boards/id/pins/id -edit pin
delete /api/boards/id/pins/id -delete pin