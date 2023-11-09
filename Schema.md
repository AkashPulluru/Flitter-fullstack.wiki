# Flittr Schema (Flickr Clone)

## Users Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| UserID          | INT       | PRIMARY KEY               |
| Username        | STRING    | UNIQUE, NOT NULL          |
| Email           | STRING    | UNIQUE, NOT NULL          |
| PasswordDigest  | STRING    | UNIQUE, NOT NULL          |
| FullName        | STRING    |                           |
| JoinDate        | DATE      | NOT NULL                  |
| Bio             | TEXT      |                           |
| Website         | STRING    |                           |
| ProfilePicture  | STRING    |                           |
| SessionToken    | STRING    | UNIQUE                    |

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
| PhotoID         | INT       | PRIMARY KEY               |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| Title           | STRING    | NOT NULL                  |
| Description     | TEXT      |                           |
| UploadDate      | DATETIME  | NOT NULL                  |
| URL             | STRING    | NOT NULL                  |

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
| AlbumID         | INT       | PRIMARY KEY               |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| Title           | STRING    | NOT NULL                  |
| Description     | TEXT      |                           |
| CreationDate    | DATE      | NOT NULL                  |

+ `UserID` references `Users`
+ index on `UserID`
+ `belongs_to :user`
+ `has_many :album_photos`

## Album_Photos Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| AlbumID         | INT       | FOREIGN KEY, NOT NULL     |
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |

+ `AlbumID` references `Albums`
+ `PhotoID` references `Photos`
+ index on `AlbumID`
+ index on `PhotoID`
+ `belongs_to :album`
+ `belongs_to :photo`

## Tags Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| TagID           | INT       | PRIMARY KEY               |
| TagName         | STRING    | UNIQUE, NOT NULL          |

+ index on `TagName`
+ `has_many :photo_tags`

## Photo_Tags Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |
| TagID           | INT       | FOREIGN KEY, NOT NULL     |

+ `PhotoID` references `Photos`
+ `TagID` references `Tags`
+ index on `PhotoID`
+ index on `TagID`
+ `belongs_to :photo`
+ `belongs_to :tag`

## Comments Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| CommentID       | INT       | PRIMARY KEY               |
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| CommentText     | TEXT      | NOT NULL                  |
| CommentDate     | DATETIME  | NOT NULL                  |

+ `PhotoID` references `Photos`
+ `UserID` references `Users`
+ index on `PhotoID`
+ index on `UserID`
+ `belongs_to :photo`
+ `belongs_to :user`

## Favorites Table
| Column Name     | Data Type | Constraints               |
|-----------------|-----------|---------------------------|
| FavoriteID      | INT       | PRIMARY KEY               |
| PhotoID         | INT       | FOREIGN KEY, NOT NULL     |
| UserID          | INT       | FOREIGN KEY, NOT NULL     |
| FavoriteDate    | DATETIME  | NOT NULL                  |

+ `PhotoID` references `Photos`
+ `UserID` references `Users`
+ index on `PhotoID`
+ index on `UserID`
+ `belongs_to :photo`
+ `belongs_to :user`

## Followers Table
| Column Name        | Data Type | Constraints               |
|--------------------|-----------|---------------------------|
| FollowerID         | INT       | PRIMARY KEY               |
| FollowingUserID    | INT       | FOREIGN KEY, NOT NULL     |
| FollowerUserID     | INT       | FOREIGN KEY, NOT NULL     |

+ `FollowingUserID` references `Users`
+ `FollowerUserID` references `Users`
+ index on `FollowingUserID`
+ index on `FollowerUserID`
+ `belongs_to :following, class_name: 'User'`
+ `belongs_to :follower, class_name: 'User'`
