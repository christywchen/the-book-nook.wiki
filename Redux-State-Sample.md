```
{
    session: {
        user: {
            "id": 1,
            "username": "demouser",
            "email": "demo@test.com",
            "first_name": "Demo",
            "last_name": "User",
            "created_at": "2022-02-15 10:06:47.86762",
            "updated_at": "2022-02-15 10:06:47.86762"
        }
    },
    users: {
        byId: {
            1: {
                "username": "demouser",
                "first_name": "Demo",
                "created_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "username": "testuser",
                "first_name": "Test",
                "created_at": "2022-02-15 10:06:47.86762"
            }
        }
    },
    book_clubs: {
        byId: {
            1: {   
                "id": 1,
                "name": "The Quarantine Club",
                "description": "The socially distanced book club.",
                "host_id": 1,
                "capacity": 5,
                "public": true,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "id": 2,
                "name": "The Quarantine Club",
                "description": "The socially distanced book club.",
                "host_id": 1,
                "capacity": 5,
                "public": true,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            }
        },
        allIds: [1, 2]
    },
    book_club_members: {
        byId: {
            1: {
                "id": 1,
                "book_club_id": 1,
                "user_id": 1
            },
            2: {
                "id": 2,
                "book_club_id": 2,
                "user_id": 1
            },
            3: {
                "id": 3,
                "book_club_id": 1,
                "user_id": 2
            }
        },
        allIds: [1, 2, 3]
    },
    book_club_chatrooms: {
        byId: {
            1: {
                "id": 1,
                "name": "General",
                "description": "General discussions. No spoilers!",
                "book_club_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "id": 2,
                "name": "Spoilers",
                "description": "Talk about spoilers here.",
                "book_club_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            3: {
                "id": 3,
                "name": "General",
                "description": "General discussions. No spoilers!",
                "book_club_id": 2,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            4: {
                "id": 4,
                "name": Spoilers,
                "description": "Talk about spoilers here.",
                "book_club_id": 2,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            }
        },
        allIds: [1, 2, 3, 4]
    },
    chatroom_messages: {
        byId: {
            1: {
                "id": 1,
                "body": "Hello there.",
                "user_id": 1,
                "chatroom_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "id": 2,
                "body": "Nice to meet you!",
                "user_id": 2,
                "chatroom_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            3: {
                "id": 3,
                "body": "Did you read the latest chapter yet?",
                "user_id": 1,
                "chatroom_id": 2,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            }
        }
    }
}
```