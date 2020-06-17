```
{
  entities: {
    users: {
      8: {
        id: 8,
        email: "jorogan@gmail.com",
        first_name: 'Joe',
        last_name: 'Rogan',
        revservations: [13],
        ratings: [8,16],
        favorites: [2,8]
      },
      12: {
        id: 12,
        email: "sasilverman@gmail.com",
        first_name: 'Sarah',
        last_name: 'Silverman',
        revservations: [19],
        ratings: [3],
        favorites: [],
      }
      ...
    },
    restaurants: {
      1: {
        id: 1,
        name: "House of Prime Rib",
        address: "1906 Van Ness Ave",
        city: "San Francisco",
        state: "California",
        zip: "94109",
        capacity: "",
        price: "$31 to $50",
        cuisine: 'Steak',
        open_time: 14:00:00,
        close_time: 22:00:00,
        phone_number: 415885405,
        description: "62 years of loyal customers can't be wrong. We are grateful to all our customers, employees, and critics (...though we may not always agree!). The only way to find out the truth is with a visit. Oft imitated, never duplicated. Thank you in advance."     
      },
      3: {
        id: 3,
        name: "Providence",
        address: "5955 Melrose Ave",
        city: "Los Angeles",
        state: "California",
        zip: "90038",
        capacity: "",
        price: "$50 and over",
        cuisine: 'Seafood',
        open_time: 18:00:00,
        close_time: 21:30:00,
        phone_number: 3234604170,
        description: "Two Michelin Stars; 2019 Best Chef: West-Michael Cimarusti, 2013, 2014, 2015, 2016, 2017 Best Restaurant, LA Times; 2010 Chef of the Year, Angeleno Magazine; 2014, 2012, 2011 and 2010 Best Chef Nominee, James Beard Foundation; Best New Restaurants, Esquire Magazine; Best New Restaurant nominee, James Beard Foundation; Best Chef "Pacific" nominee, James Beard Foundation; Best Seafood Restaurant, Los Angeles Magazine; Top 40 Restaurants in the United States, Gayot.com; Top 50 Restaurants in the United States, Gourmet Magazine."     
      },
      8: {
        id: 8,
        name: "Bouchon at The Venetian",
        address: "3355 Las Vegas Blvd South",
        city: "Las Vegas",
        state: "Nevada",
        zip: "89109",
        capacity: "",
        price: "$31 to $50",
        cuisine: 'French',
        open_time: 15:00:00,
        close_time: 22:00:00,
        phone_number: 7024146200,
        description: "Thomas Keller's Bouchon is located in the Venetian Resort-Hotel-Casino, Venezia Tower. Renowned designer Adam D. Tihany has masterfully created a beautiful interior that features a magnificent French pewter bar, a vibrant mosaic floor, deep blue velvet banquettes, antique light fixtures and an expansive hand-painted mural by noted French artist Paulin Paris. The exquisite décor is the perfect setting for Bouchon’s culinary delights. Chef Crain rediscovers the classics, using historical reference points and classic French techniques, combined with a modern approach. The menu offers classic bistro dishes including steak frites, roasted chicken, quiche, boudin noir, pot de crème and profiteroles. The selection of fruits de mer is celebrated as one of the finest in Las Vegas. The seasonal menu changes throughout the year and is enhanced by a blackboard menu featuring the best products available each day. Flawlessly executed in every aspect, Bouchon delights both the palate and the eye"     
      },
      13: {
        id: 13,
        name: "Koi",
        address: "40 West 40th Street",
        city: "New York",
        state: "New York",
        zip: "10018",
        capacity: "",
        price: "$31 to $50",
        cuisine: 'Japanese',
        open_time: 17:30:00,
        close_time: 23:30:00,
        phone_number: 2129213330,
        description: "Rich earth tones of orange, red and brown impart warmth to the cool and tranquil space. Thin tapestries of translucent rose fabric are embellished with flame motifs and suspended from the ceiling, creating a separate seating area perfect for a light bite near the large front windows. Famous for its unique and mouth-watering interpretation of Japanese cuisine. Upscale Japanese fare is given a jolt of new life through an innovative use of ingredients, resulting in refreshing and exciting flavor combinations. Crispy Rice with Spice Tuna, an addictive version of the classic spicy tuna roll, featuring warm grilled rice topped with a thick layer of cool, savory tuna. Baked Crab Roll, for which succulent fresh crabmeat is wrapped in a thin rice crepe paper dotted with sesame seeds and baked to perfection. Hamachi Fusion with Soy-Citrus and Truffle Essence all artfully plated by Koi’s skilled culinary team."     
      }
      ...
    },
    reservations: {
      2: {
        id:2,
        restaurant_id: 13,
        user_id: 8,
        time: 19:00:00,
        date: 08/08/2020,
        party: 5
      },
      11: {
        id:11,
        restaurant_id: 1,
        user_id: 4,
        time: 14:15:00,
        date: 12/18/2020,
        party: 2
      }
      ...
    },
    ratings: {
      14: {
        id:14,
        restaurant_id: 8,
        user_id: 8,
        overall: 4,
        food: 4,
        service: 5,
        ambience: 5,
        value: 3,
        noise: "Moderate",
        review: "Wonderfood as expected. Over Server was friendly and very helpful pointing out dining options as well as keeping the kids entertained! A must place in Vegas."
      },
      22: {
        id: 22,
        restaurant_id: 5 ,
        user_id: 3,
        overall: 3,
        food: 3,
        service: 2,
        ambience: 2,
        value: 5,
        noise: "Loud",
        review: "Want a place for cheap food. Conveiently located in the food court. Not the best, but they give you a lot. So it is worth it"
      }
      ...
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reservations: ["Invalid Reservation, Please select another time!"],
  },
  session: { currentUserId: 4 }
}
```