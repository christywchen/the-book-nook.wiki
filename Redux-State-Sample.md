```
{
    session: {
        user: {
            created_at: 'Tue, 15 Mar 2022 15:51:05 GMT',
            dob: null,
            email: 'demo@demo.io',
            first_name: 'Demo',
            id: 1,
            is_online: true,
            last_name: 'User',
            updated_at: 'Tue, 15 Mar 2022 15:51:05 GMT',
            username: 'demo'
        }
    },
    user: {
        byId: {
            '1': {
                created_at: 'Tue, 15 Mar 2022 15:51:05 GMT',
                dob: null,
                email: 'demo@demo.io',
                first_name: 'Demo',
                id: 1,
                is_online: true,
                last_name: 'User',
                updated_at: 'Tue, 15 Mar 2022 15:51:05 GMT',
                username: 'demo'
            },
            '2': {
                created_at: 'Tue, 15 Mar 2022 15:51:05 GMT',
                dob: null,
                email: 'jenna@jenna.io',
                first_name: 'Jenna',
                id: 2,
                is_online: false,
                last_name: 'Lee',
                updated_at: 'Tue, 15 Mar 2022 15:51:05 GMT',
                username: 'jenna'
            },
        },
        allUserIds: [1, 2],
    },
    bookClub: {
        byId: {
            '1': {
                capacity: 5,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                description: 'Just a group of people reading during quarantine.',
                host_id: 1,
                id: 1,
                image_name: null,
                image_url: 'https://i.imgur.com/LjA4Krb.jpg',
                is_public: true,
                name: 'The Quarantine Club',
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT'
            },
            '2': {
                capacity: 8,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                description: 'For anyone who enjoys reading plays and watching musicals.',
                host_id: 1,
                id: 2,
                image_name: null,
                image_url: 'https://i.imgur.com/uYtirr6.jpg',
                is_public: true,
                name: 'Westside Stories',
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT'
            },
        allIds: [1, 2],
    },
    bookClubMember: {
        userMembershipsByClubId: {
            '1': {
                book_club_id: 1,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                id: 3,
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                user_id: 1
            },
            '2': {
                book_club_id: 1,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                id: 2,
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                user_id: 2
            },
        },
    },
    book: {
        byId: {
            '1': {
                author: 'Jean-Dominique Bauby',
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                id: 1,
                image_name: null,
                image_url: 'https://i.imgur.com/wpX1lf4.jpg',
                isbn13: '9780375701214',
                language: 'English',
                original_title: 'Le Scaphandre et le Papillon',
                pages: 132,
                publication_year: 1998,
                synopsis: 'A memoir by journalist Jean-Dominique Bauby. It describes his life before and after a massive stroke left him with locked-in syndrome.',
                title: 'The Diving Bell and the Butterfly',
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT'
            },
            '2': {
                author: 'Janet Fitch',
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                id: 2,
                image_name: null,
                image_url: 'https://i.imgur.com/oEKA2PT.jpg',
                isbn13: '9780316182546',
                language: 'English',
                original_title: null,
                pages: 446,
                publication_year: 2001,
                synopsis: 'Everywhere hailed as a novel of rare beauty and power, White Oleander tells the unforgettable story of Ingrid, a brilliant poet imprisoned for murder, and her daughter, Astrid, whose odyssey through a series of Los Angeles foster homes--each its own universe, with its own laws, its own dangers, its own hard lessons to be learned--becomes a redeeming and surprising journey of self-discovery.',
                title: 'White Oleander',
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT'
            },
        },
        allIds: [1, 2],
    },
    bookClubBook: {
        byId: {
            '1': {
                added_by_id: 1,
                book_club_id: 1,
                book_id: 2,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                id: 1,
                status: 1,
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT'
            },
            '2': {
                added_by_id: 1,
                book_club_id: 1,
                book_id: 1,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                id: 2,
                status: 2,
                updated_at: 'Tue, 15 Mar 2022 15:51:08 GMT'
            },
        },
    },
    bookClubChatroom: {
        byId: {
            '1': {
                book_club_id: 1,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                description: null,
                id: 21,
                name: 'General',
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
            },
            '2': {
                book_club_id: 1,
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
                description: null,
                id: 22,
                name: 'Spoilers',
                created_at: 'Tue, 15 Mar 2022 15:51:08 GMT',
            },
        },
    },
    chatroomMessage: {
        byChatroomId: {
        '1': {
            '1': {
                body: 'Hello there',
                chatroom_id: 1,
                updated_at: 'Wed, 16 Mar 2022 16:43:03 GMT'
                id: 1,
                updated_at: 'Wed, 16 Mar 2022 16:43:03 GMT'
                user_id: 1
            },
            '2': {
                body: 'No spoilers please.',
                chatroom_id: 1,
                updated_at: 'Wed, 16 Mar 2022 16:43:03 GMT'
                id: 2,
                updated_at: 'Wed, 16 Mar 2022 16:43:03 GMT'
                user_id: 2
            },
        },
    },
}
```