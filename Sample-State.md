```javascript entities: {
  users: {
    1: {
      id: 1,
      username: 'muz',
      email: 'muz@amazon.com'
    },
    2: {
      id: 2,
      username: 'amazon101',
      email: 'amazon@google.com'
    },
    3: {
      id: 3,
      username: 'google101',
      email: 'google@apple.com'
    }
  }

  reviews: {
    1: {
      id: 1,
      user_id: 1,
      product_id: 1,
      body: 'This is awesome'
    },
    2: {
      id: 2,
      user_id: 2,
      product_id: 1,
      body: 'Could be better'
    },
    3: {
      id: 3,
      user_id: 3,
      product_id: 1,
      body: 'Sucks'
    }
  },

  cart: {
    1: {
      id: 1,
      user_id: 1,
      products: [1]
  },

  product: {
    1: {
      id: 1,
      user_id: 1
      merchant_id: 1
    }
  },

  ui: {
    loading: true/false,
    modal: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
  },

  session: { 
    currentUserId: 1 
    }
  }
}