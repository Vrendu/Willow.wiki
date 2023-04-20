```javascript...
{
  listings: {
    1:
      {
        id: 1,
        address: '1310 Fillmore St',
        city: 'San Francisco',
        state: 'CA',
        zip_code: '94110',
        price: 1200000,
        bedrooms: 2,
        bathrooms: 2,
        square_feet: 1500,
        created_at: '2023-04-13T12:34:56.789Z',
        updated_at: '2023-04-13T12:34:56.789Z'
      },
    2: 
      {
        id: 2,
        address: '4576 Shawnee Way',
        city: 'Pleasanton',
        state: 'CA',
        zip_code: '94588',
        price: 850000,
        bedrooms: 4,
        bathrooms: 3,
        square_feet: 1000,
        created_at: '2023-04-12T09:12:34.567Z',
        updated_at: '2023-04-12T09:12:34.567Z'
      }
    
  },
  favorites: {
    1: 
      {
        id: 1,
        user_id: 1,
        listing_id: 1,
        created_at: '2023-04-13T12:34:56.789Z',
        updated_at: '2023-04-13T12:34:56.789Z'
      },
    2:
      {
        id: 2,
        user_id: 1,
        listing_id: 2,
        created_at: '2023-04-12T09:12:34.567Z',
        updated_at: '2023-04-12T09:12:34.567Z'
      }
  },
  user: {
    1: {
      id: 1,
      email: 'johndoe@example.com',
      created_at: '2023-04-13T12:34:56.789Z',
      updated_at: '2023-04-13T12:34:56.789Z'
    }
  },
  ui: 
    {
       loading: true
       modal: true
    }
  errors: 
   {
    login: ["Incorrect username/password combination"]
   }
}
```