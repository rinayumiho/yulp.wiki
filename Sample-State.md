```
{
  entities: {
    businesses: {
      1: {
        id: 1,
        name: "Texas Roadhouse",
        website: "https://www.texasroadhouse.com/locations/pennsylvania/bensalem",
        phone: "(215)639-7427",
        address: "1545 Street Rd Bensalem, PA 19020",
        longitude: -74.93602683103973,
        latitude: 40.111584634060605, 
        price: 2,
        categories: "Steak American Grill",
        claimed: true
      },
      5: {
        id: 5,
        name: "Shake Shack",
        website: "https://www.shakeshack.com/location/university-city",
        phone: "(267)338-3464",
        address: "3200 Chestnut St Philadelphia, PA 19104"
        longitude: -74.93602683103973,
        latitude: 40.111584634060605, 
        price: 3,
        categories: "Burger American Fast-Food",
        claimed: true
      },
    },
    business_hours: {
      3: {
        id: 3,
        businessId: 4,
        mondayHour: "11:00 AM - 10:00 PM",
        tuesdayHour: "11:00 AM - 10:00 PM",
        wednesdayHour: "11:00 AM - 10:00 PM",
        thursdayHour: "11:00 AM - 10:00 PM",
        fridayHour: "11:00 AM - 10:00 PM",
        saturdayHour: "11:00 AM - 10:00 PM",
        sundayHour: "11:00 AM - 10:00 PM"
      },
      7: {
        id: 7,
        businessId: 10,
        mondayHour: "9:00 AM - 9:00 PM",
        tuesdayHour: "9:00 AM - 9:00 PM",
        wednesdayHour: "9:00 AM - 9:00 PM",
        thursdayHour: "9:00 AM - 9:00 PM",
        fridayHour: "10:00 AM - 10:00 PM",
        saturdayHour: "9:00 AM - 10:00 PM",
        sundayHour: "9:00 AM - 7:00 PM"
      },
    },
    users: {
      6: {
        id: 1,
        firstName: "Jack",
        lastName: "Bush"
        email: "jb@gmail.com",
      },
      8: {
        id: 8,
        firstName: "Kelly",
        lastName: "Goodman"
        email: "kellyg@gmail.com",
      }
    },
    reviews: {
      1: {
        id: 1,
        body: "Yummy! I like it!",
        userId: 2,
        businessId: 7,
        stars: 4,
      },
      2: {
        id: 2,
        body: "I don't recommond it because it's pricy",
        user_id: 1,
        businessId: 13,
        stars: 1,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    ReviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 2 }
}
```