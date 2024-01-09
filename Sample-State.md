```js
{
  "entities": {
    "trails": {
      "1": {
        "id": 1,
        "name": "Sunset Trail",
        "location": "Mountain View",
        "length": 4,
        "difficulty": "Easy",
        "description": "A beginner friendly trail."
      },
      "2": {
        "id": 2,
        "name": "Canyon Ridge",
        "location": "Boulder",
        "length": 8,
        "difficulty": "Moderate",
        "description": "Challenging for the average person."
      }
    },
    "users": {
      "11": {
        "id": 11,
        "username": "trail_explorer",
        "imgUrl": null
      },
      "25": {
        "id": 25,
        "username": "nature_lover",
        "imgUrl": "https://something.com/user25.jpg"
      }
    },
    "reviews": {
      "101": {
        "id": 101,
        "userId": 25,
        "trailId": 1,
        "rating": 4,
        "comment": "A scenic trail perfect for the family."
      }
    }
  },
  "ui": {
    "loading": true/false,
    "modal": true/false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "reviewForm": ["Rating must be provided"]
  },
  "session": {
    "currentUserId": 25
  }
}
```