Sample State
```javascript
{
entities: {
  users: {
    1: {
      id: 1,
      email: 'Andy@gmail.com',
      name: 'Andy Smith'
      }
  },
  business: {
    1: {
      id: 1,
      name: 'Chipotle',
      location: '123 Main St',
      rating: '4.5',
      phone_number: '(123)456-7689',
      website: 'chipotle.com',
      open_hours: 'Mon 10am-10pm, Tues 10am - 8pm',
      amenities: 'Delivery, Takeout, Accepts Credit Card, Accepts Apple Pay',
    },
   
  },
  reviews: {
    1: {
    	id: 1,
    	body: 'This restaurant was good',
    	rating: '4',
    	user_id: 1,
    	restaurant_id: 1,
    	date: '01/01/2021',
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    review: ["Rating can't be blank"], ["Body of the review can't be blank"]
  },
  session: { currentUserId: 1 }

}