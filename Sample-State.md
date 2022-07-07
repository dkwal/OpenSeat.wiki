```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Dan",
                lastName: "Wallace",
                email: "coolemail@website.com",
                reservations: [5],
                reviews: [7],
                favoritedRestaurnts: [9]
            }
        },
        restaurants: {
            3: {
                id: 3,
                name: "La Costena",
                description: "Custom burritos made to order",
                address: "235 E Middlefield Rd #1A, Mountain View, CA 94043",
                phoneNumber: "(650) 967-0507",
                menu: "http://costena.com/",
                priceRange: "$10 - $15",
                foodType: "Mexican",
                reservations: [5],
                reviews: [7]
            }
        },
        reservations: {
            5: {
                id: 5,
                userId: 1,
                restaurantId: 3,
                firstName: "Dan",
                lastName: "Wallace",
                date: "Thursday, July 7, 2022",
                time: "7:30 PM",
                partySize: 2

            }
        },
        reviews: {
            7: {
                id: 7,
                userId: 1,
                restaurantId: 3,
                body: "Best burritos I've ever had!",
                overallRating: 5,
                foodRating: 5,
                serviceRating: 5,
                ambienceRating: 5
            }
        },
        favorites: {
            9: {
                id: 9,
                userId: 1,
                restaurantId: 3
            }
        }
    }
    ui: {
        modal: true/false
    }
    errors: {
        login: "Email or password is incorrect"
    }
}
```