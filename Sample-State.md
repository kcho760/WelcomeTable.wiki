```javascript
{
    entities: {
        users: {
            1: {
                id:1,
                username: "kcho760",
                email: "kcho760@gmail.com",
            },

            2: {
                id:2,
                username: "jsmith",
                email: "john.smith@example.com",
            },

            3: {
                id:3,
                username: "ejones",
                email: "emily.jones@example.com",
            }
        }

        restaurants: {
            1: {
                id: 1,
                name: "Genesis House",
                address: "40A 10th Ave",
                city: "New York",
                state: "NY",
                zipCode: "10014",
                cuisine: "Korean",
                rating: 5.0,
                phone: "(855) 444-0836",
                website: "https://www.genesishouse.com",
                price: "$$$$"
            },

            2: {
                id: 2,
                name: "Mamma Mia Trattoria",
                address: "123 Main Street",
                city: "Chicago",
                state: "IL",
                zipCode: "60601",
                cuisine: "Italian",
                rating: 4.5,
                phone: "(312) 555-7890",
                website: "https://www.mammamiatrattoria.com",
                price: "$$"
              },

            3: {
                id: 3,
                name: "Sushi Palace",
                address: "789 Elm Avenue",
                city: "San Francisco",
                state: "CA",
                zipCode: "94101",
                cuisine: "Japanese",
                rating: 4.2,
                phone: "(415) 123-4567",
                website: "https://www.sushipalace.com",
                price: "$$$"
              } 
        }
        reservations: {
            1: {
                id: 1,
                userId: 1,
                restaurantId: 2,
                reservationDate: "2023-05-23",
                time: "15:30",
                partySize: 4,
                notes: "Here to celebrate my birthday!"
            },
            2: {
                id: 2,
                userId: 3,
                restaurantId: 3,
                reservationDate: "2023-06-10",
                time: "19:00",
                partySize: 2,
                notes: "Vegetarian preferences"
            }
        }
        Reviews: {
            1: {
                id:1,
                authorId: 1,
                restaurant_id: 2,
                body: "This place was amaizing!"
            },
            reviews: {
                2: {
                    id: 2,
                    authorId: 3,
                    restaurantId: 1,
                    body: "The food was delicious and the service was exceptional!"
                }
            }
            
        }
    },
    errors:{
        login: ["Incorrct username, Incorrect password"],
        signup: ["Username cannot be empty", "Password cannot be empty", "Password must be 6 characters"]
    },
    session: {currentUserId: 1}
}
```