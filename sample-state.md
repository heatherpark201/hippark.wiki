``` js
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Heather",
                lastName: "Park",
                email: "heatherpark201@gmail.com",
                phoneNumber: 201-527-7876
            },  
            2: {
                id: 2,
                firstName: "Ian",
                lastName: "Verger",
                email: "IanVerger@gmail.com",
                phoneNumber: 305-111-2222
            }
        },
        spots: {
            1: {
                id: 1,
                hostId: 2,
                title: "Paradise Shore Camp",
                streetAddress: "555 W Arizona Rd",
                city: "Moab",
                state: "Utah",
                zipCode: 34543,
                country: "USA",
                region: "Rockies",
                listingType: "Campground",
                max_guests: 5,
                price: "$50",
                isLive: "false"
            },
            2: {
                id: 2,
                hostId: 5,
                title: "Moonrock Palace",
                streetAddress: "23 FortyAcres Rd",
                city: "McChicken",
                state: "Texas",
                zipCode: 54334,
                country: "USA",
                region: "Southwest",
                listingType: "RV Park",
                max_guests: 10,
                price: "$300",
                isLive: "false"
            }
        },
        reservations: {
            45: {
                renterId: 1,
                listingId: 7,
                numGuests: 2,
                startDate: 7/12/2022,
                endDate: 7/30/2022
            }
        },

        reviews: {
            500: {
                id: 34,
                reviewerId: 1,
                spotId: 2,
                title: "Awesome stay 10/10!",
                description: "I really loved my stay at this place",
                recommends: true,
                rating: 97
            }
        }
    },
    ui: {
       loading: true/false,
       modal: true/false
    },
    errors: {
       login: ["Incorrect username/password combination"],
    },
    session: { currentUserId: 1 }
}

```