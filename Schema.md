# Flittr Schema (Flickr Clone)

## Users Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| UserID          | int       | primary key               |
| Username        | string    | unique, not null          |
| Email           | string    | unique, not null          |
| PasswordDigest  | string    | unique, not null          |
| FullName        | string    |                           |
| JoinDate        | date      | not null                  |
| Bio             | string    |                           |
| Website         | string    |                           |
| ProfilePicture  | string    |                           |
| SessionToken    | string    | unique                    |

+ index on `Username, unique: true`
+ index on `Email, unique: true`
+ `has_many :photos`
+ `has_many :albums`
+ `has_many :comments`
+ `has_many :favorites`
+ `has_many :followings`
+ `has_many :followers`

## Photos Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| PhotoID         | int       | primary key               |
| UserID          | int       | foreign key, not null     |
| Title           | string    | not null                  |
| Description     | string    |                           |
| UploadDate      | datetime  | not null                  |
| URL             | string    | not null                  |

+ `UserID` references `Users`
+ index on `UserID`
+ `belongs_to :user`
+ `has_many :album_photos`
+ `has_many :photo_tags`
+ `has_many :comments`
+ `has_many :favorites`

## Albums Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| AlbumID         | int       | primary key               |
| UserID          | int       | foreign key, not null     |
| Title           | string    | not null                  |
| Description     | string    |                           |
| CreationDate    | date      | not null                  |

+ `UserID` references `Users`
+ index on `UserID`
+ `belongs_to :user`
+ `has_many :album_photos`

## Album_Photos Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| AlbumID         | int       | foreign key, not null     |
| PhotoID         | int       | foreign key, not null     |

+ `AlbumID` references `Albums`
+ `PhotoID` references `Photos`
+ index on `AlbumID`
+ index on `PhotoID`
+ `belongs_to :album`
+ `belongs_to :photo`

## Tags Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| TagID           | int       | primary key               |
| TagName         | string    | unique, not null          |

+ index on `TagName`
+ `has_many :photo_tags`

## Photo_Tags Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| PhotoID         | int       | foreign key, not null     |
| TagID           | int       | foreign key, not null     |

+ `PhotoID` references `Photos`
+ `TagID` references `Tags`
+ index on `PhotoID`
+ index on `TagID`
+ `belongs_to :photo`
+ `belongs_to :tag`

## Comments Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| CommentID       | int       | primary key               |
| PhotoID         | int       | foreign key, not null     |
| UserID          | int       | foreign key, not null     |
| CommentText     | string    | not null                  |
| CommentDate     | datetime  | not null                  |

+ `PhotoID` references `Photos`
+ `UserID` references `Users`
+ index on `PhotoID`
+ index on `UserID`
+ `belongs_to :photo`
+ `belongs_to :user`

## Favorites Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| FavoriteID      | int       | primary key               |
| PhotoID         | int       | foreign key, not null     |
| UserID          | int       | foreign key, not null     |
| FavoriteDate    | datetime  | not null                  |

+ `PhotoID` references `Photos`
+ `UserID` references `Users`
+ index on `PhotoID`
+ index on `UserID`
+ `belongs_to :photo`
+ `belongs_to :user`

## Followers Table
| Column Name        | Data Type | Constraints               |
|--------------------|-----------|---------------------------|
| FollowerID         | int       | primary key               |
| FollowingUserID    | int       | foreign key, not null     |
| FollowerUserID     | int       | foreign key, not null     |

+ `FollowingUserID` references `Users`
+ `FollowerUserID` references `Users`
+ index on `FollowingUserID`
+ index on `FollowerUserID`
+ `belongs_to :following, class_name: 'User'`
+ `belongs_to :follower, class_name: 'User'`
