```javascript
{
  entitites: {
    users: {
      1: {
        id: 1,
        spot_id: 1,
        first_name: 'andrew',
        last_name: 'huang',
        email: 'andrewhuangg@appacademy.com',
      }
    },
    bookings: {
      1: {
        guest_id: 1,
        spot_id: 1,
        num_guest: 4,
        total_price: 150,
        check_in: 9/3/2019,
        check_out: 9/6/2019,
      }
    },
    spots: {
      1: {
        id: 1,
        host_id, 1,
        title: 'the great escape',
        description: 'fyre festival',
        price: 150,
        group_size: 4,
        filter: 'pets allowed',
        picture_url 'tofu@appacademy.com',
      }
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
  session: { current_user_id: 1 }
}
```