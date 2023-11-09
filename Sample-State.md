## Sample State for Flittr (Flickr clone)

```json

{
  "entities": {
    "users": {
      "1": {
        "UserID": 1,
        "Username": "photographyenthusiast",
        "Email": "enthusiast@example.com",
        "PasswordDigest": "hashed_password",
        "FullName": "John Doe",
        "JoinDate": "2023-01-01",
        "Bio": "Capturing moments forever with pictures",
        "Website": "https://photographyenthusiast.com",
        "ProfilePicture": "https://example.com/profile.jpg",
        "SessionToken": "abcdefghijk"
      }
    },
    "photos": {
      "101": {
        "PhotoID": 101,
        "UserID": 1,
        "Title": "Sunset Bliss",
        "Description": "A sunset by the lake.",
        "UploadDate": "2023-02-15",
        "URL": "https://example.com/photos/101.jpg"
      }
    },
    "albums": {
      "201": {
        "AlbumID": 201,
        "UserID": 1,
        "Title": "Natures is Wonderful",
        "Description": "A bunch of nature photography.",
        "CreationDate": "2023-03-10"
      }
    },
    "album_photos": {
      "301": {
        "AlbumID": 201,
        "PhotoID": 101
      }
    },
    "tags": {
      "401": {
        "TagID": 401,
        "TagName": "sunset"
      }
    },
    "photo_tags": {
      "501": {
        "PhotoID": 101,
        "TagID": 401
      }
    },
    "comments": {
      "601": {
        "CommentID": 601,
        "PhotoID": 101,
        "UserID": 1,
        "CommentText": "Hello World It's Akash!",
        "CommentDate": "2023-02-16"
      }
    },
    "favorites": {
      "701": {
        "FavoriteID": 701,
        "PhotoID": 101,
        "UserID": 1,
        "FavoriteDate": "2023-02-16"
      }
    },
    "followers": {
      "801": {
        "FollowerID": 801,
        "FollowingUserID": 1,
        "FollowerUserID": 2,
        "FollowDate": "2023-02-14"
      }
    }
  },
  "errors": {
    "photoUpload": ["The photo file is too large"],
    "albumCreation": ["Album title cannot be blank"]
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "session": {
    "currentUserId": 1
  }
}
