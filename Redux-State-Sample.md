```
{
    session: {
        user: {
            "id": 1,
            "username": "demouser",
            "email": "demo@test.com",
            "is_online": true,
            "created_at": "2022-02-15 10:06:47.86762",
            "updated_at": "2022-02-15 10:06:47.86762"
        }
    },
    user: {
        byId: {
            1: {
                "username": "demouser",
                "first_name": "Demo",
                "last_name": "User",
                "is_online": true,
                "created_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "username": "testuser",
                "first_name": "Test",
                "created_at": "2022-02-15 10:06:47.86762"
            }
        },
        allUserIds: [1, 2]
    },
    bookClub: {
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
    bookClubMember: {
        userMembershipsByClubId: {
            1: {
                "id": 1,
                "book_club_id": 1,
                "user_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "id": 2,
                "book_club_id": 2,
                "user_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            3: {
                "id": 3,
                "book_club_id": 1,
                "user_id": 2,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            }
        },
        allMembershipsByClubId: {
            4: {
                "id": 1,
                "book_club_id": 1,
                "user_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            5: {
                "id": 2,
                "book_club_id": 2,
                "user_id": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            6: {
                "id": 3,
                "book_club_id": 1,
                "user_id": 2,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            }
        },
    },
    book: {
        byId: {
            1: {
                "id": 1,
                "title": "House of Leaves",
                "author": "Mark Z. Danielewski",
                "synopsis": null,
                "image_url": "https://i.imgur.com/LmUrKNJ.jpg",
                "isbn13": "9780385603102",
                "original_title": null,
                "language": "English",
                "publication_year": 2000,
                "pages": 710,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "id": 2,
                "title": "The Principles of Uncertainty",
                "author": "Maira Kalman",
                "synopsis": null,
                "image_url": "https://i.imgur.com/LLGsLuq.jpg",
                "isbn13": "9781594201349",
                "original_title": null,
                "language": "English",
                "publication_year": 2007,
                "pages": 336,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            }
        },
        allIds: [1, 2]
    },
    bookClubBook: {
        byId: {
            1: {
                "id": 2,
                "book_club_id": 1,
                "book_id": 1,
                "added_by_id": 1,
                "status": 2,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            },
            2: {
                "id": 2,
                "book_club_id": 1,
                "book_id": 2,
                "added_by_id": 1,
                "status": 1,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
            }
        }
    },
    bookClubChatroom: {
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
    chatroomMessage: {
        byChatroomId: {
            1: {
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
            2: {
                3: {
                "id": 3,
                "body": "Did you read the latest chapter yet?",
                "user_id": 1,
                "chatroom_id": 2,
                "created_at": "2022-02-15 10:06:47.86762",
                "updated_at": "2022-02-15 10:06:47.86762"
                },
                4: {
                    "id": 3,
                    "body": "Not yet!",
                    "user_id": 2,
                    "chatroom_id": 2,
                    "created_at": "2022-02-15 10:06:47.86762",
                    "updated_at": "2022-02-15 10:06:47.86762"
                }
            }
        }
    }
}
```