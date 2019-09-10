```javascript
{
  entitites: {
    users: {
      1: {
        id: 1,
        spotId: 1,
        firstName: 'andrew',
        lastName: 'huang',
        email: 'andrewhuangg@appacademy.com',
      }
    },
    bookings: {
      1: {
        guestId: 1,
        spotId: 1,
        numGuest: 4,
        totalPrice: 150,
        checkIn: 9/3/2019,
        checkOut: 9/6/2019,
      }
    },
    spots: {
      1: {
        id: 1,
        hostId, 1,
        title: 'the great escape',
        description: 'fyre festival',
        price: 150,
        groupSize: 4,
        filter: 'pets allowed',
      }
    },
    reviews: {
     1: {
        id: 1,
        authorId, 1,
        spotId: 1,
        title: 'fyre festival',
        body: 'ooof',
        groupSize: 4,
      }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ['incorrect username/password'],
    booking: ['invalid guest amount'],
    date: ['invalid date'],
    email: ['invalid email'],
  },
  session: { currentUserId: 1 }
}
```