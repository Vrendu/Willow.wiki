```
{
  listings: {
    data: [
      {
        id: 1,
        address: '1310 Fillmore St',
        city: 'San Francisco',
        state: 'CA',
        zip_code: '94110',
        price: 1200000,
        bedrooms: 3,
        bathrooms: 2,
        square_feet: 1500,
        created_at: '2023-04-13T12:34:56.789Z',
        updated_at: '2023-04-13T12:34:56.789Z'
      },
      {
        id: 2,
        address: '4576 Shawnee Way',
        city: 'Pleasanton',
        state: 'CA',
        zip_code: '94588',
        price: 850000,
        bedrooms: 2,
        bathrooms: 1,
        square_feet: 1000,
        created_at: '2023-04-12T09:12:34.567Z',
        updated_at: '2023-04-12T09:12:34.567Z'
      }
    ],
    loading: false,
    error: null
  },
  favorites: {
    data: [
      {
        id: 1,
        user_id: 1,
        listing_id: 1,
        created_at: '2023-04-13T12:34:56.789Z',
        updated_at: '2023-04-13T12:34:56.789Z'
      },
      {
        id: 2,
        user_id: 1,
        listing_id: 2,
        created_at: '2023-04-12T09:12:34.567Z',
        updated_at: '2023-04-12T09:12:34.567Z'
      }
    ],
    loading: false,
    error: null
  },
  user: {
    data: {
      id: 1,
      email: 'johndoe@example.com',
      created_at: '2023-04-13T12:34:56.789Z',
      updated_at: '2023-04-13T12:34:56.789Z'
    },
    loading: false,
    error: null
  },
  map: {
    center: {
      lat: 37.7749,
      lng: -122.4194
    },
    zoom: 12,
    markers: [
      {
        id: 1,
        position: {
          lat: 37.47,
          lng: -122.2612
        },
        address: '1310 Fillmore St',
        price: 1200000
      },
      {
        id: 2,
        position: {
          lat: 37.691269
          lng: -121.880282
        },
        address: '4576 Shawnee Way',
        price: 850000
      }
    ]
  },
  search: {
    query: '',
    results: [],
    loading: false,
    error: null
  }
}
```