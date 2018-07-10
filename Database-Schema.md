# Users Table
***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| username | string | not null, unique, indexed |
| email | string | not null, unique, indexed |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created at | date time | not null |
| updated at | date time | not null |

# Playlist Table
***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| playlist_name | string | not null |
| creator_id | integer | not null, unique, indexed |
| created at | date time | not null |
| updated at | date time | not null |

creator_id references Users

# Song Table
***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| song_name  | string | not null |
| artist_id  | string | not null |
| album_id  | string | not null |
| created at | date time | not null |
| updated at | date time | not null |

Artist_id references artists
Album_id references albums

# Song_to_playlist Join table

***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| song_id  | integer | not null |
| playlist_id  | integer | not null |

Song_id references songs
Playlist_id references playlists

# Artist_Table
***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| artist_name  | string | not null |
| created at | date time | not null |
| updated at | date time | not null |

# Album_Table
***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| album_name  | string | not null |
| artist_id  | integer| not null |
| created at | date time | not null |
| updated at | date time | not null |

Artist_id references artists

# Friend Table
***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| friender_id | integer | not null, indexed |
| friendee_id | integer | not null, indexed |
| created at | date time | not null |
| updated at | date time | not null |

friender_id and friendee_id reference users

# Follow Table
***
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | integer | not null, primary key |
| follower_id | integer | not null, indexed |
| playlist_id | integer | not null, indexed |
| created at | date time | not null |
| updated at | date time | not null |

follower_id references users
playlist_id references playlists