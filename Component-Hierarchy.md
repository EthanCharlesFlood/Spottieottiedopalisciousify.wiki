# Functional Component Heirarchy
***
* Root
  * App
    * Navbar
    * Sidebar
    * Mainpage
    * AudioFooter
***
# Navbar
* Navbar
  * Components
    * SessionButtons + SessionButtonsContainer

***
# Sidebar
* Sidebar
  * Components
    * SidebarButtons + SidebarButtonsContainer
      * State: session
      * Search + SearchContainer
***
# Playlists

* PlaylistIndexContainer + PlaylistIndex
  * Route: /#/playlists
  

* PlaylistShowContainer + PlaylistShow
  * Route: /#/playlist/:playlistId
  

# Artists

* ArtistIndexContainer + ArtistIndex
  * Route: /#/artists

# Albums

* AlbumIndexContainer + AlbumIndex
  * Route /#/artist/:artist_id/albums

# Songs

* SongsIndexContainer + SongsIndex
  * Route /#/artist/:artist_id/abum/:

***
# Session
* SessionFormContainer + SessionForm
  * Route: /#/login and /#/signup
  * State: errors.login

***
# UserSearch

* UserSearchContainer + UserSearch
  * Route: /#/
  * State: ui
  * Components:
    * UserSearchIndexItem
    * State: none
***
# AudioFooterBar

* AudioFooterBar + AudioFooterBarContainer
  * State: song + progressbar
  
    

    







