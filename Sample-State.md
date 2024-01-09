```js
{
  "entities": {
    "trails": {
      "1": {
        "id": 1,
        "name": "Sunset Trail",
        "location": "Mountain View",
        "length": 5.2,
        "difficulty": "Easy",
        "description": "A scenic trail suitable for all skill levels."
      },
      "2": {
        "id": 2,
        "name": "Canyon Ridge",
        "location": "Boulder",
        "length": 7.8,
        "difficulty": "Moderate",
        "description": "Challenging elevations with rewarding vistas."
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
        "imgUrl": "https://example.com/user25.jpg"
      }
    },
    "reviews": {
      "101": {
        "id": 101,
        "userId": 25,
        "trailId": 1,
        "rating": 4,
        "comment": "Beautiful trail, great for a family hike."
      }
    }
  },
  "ui": {
    "loading": true/false,
    "modal": true/false
  },
  "errors": {
    "login": [],
    "reviewForm": ["Rating must be provided"]
  },
  "session": {
    "currentUserId": 25
  }
}
```