# HTML

GET RootPageUrl

# API ENDPOINTS

## USERS

POST /api/users - Sign up.

## SESSIONS

POST /api/session - Sign in.

DELETE /api/session - Sign out.

## PLAYLISTS

GET /api/playlists - List of playlists.

GET /api/playlists/:id - View a specific playlist

POST /api/playlists - Create a playlist

UPDATE /api/playlists/:id - Edit a playlist

DELETE /api/playlists/:id - Delete a playlist

GET /API/playlists/songs/:id - Play a song

POST /API/playlists/songs/ - Add a song

DELETE /API/playlists/songs/ - Remove a song

# FRONTEND ROUTES

/

/login

/singup

/playlists

/users/:id -users page with playlists

/playlists/new -create a playlist

/playlists/:playlist_id -update a playlist

/playlists/:playlist_id/edit -edit a playlist

/Playlists/:playlist_id/:song_id - play a song 

