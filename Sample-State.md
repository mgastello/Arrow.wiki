```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: "Eric",
        lastName: "Lugo",
        email: "ericllugo@gmail.com"
      },
      2: {
        id: 2,
        firstName: "Benjamin",
        lastName: "Wofford",
        email: "benjaminjwofford@gmail.com"
      },
      3: {
        id: 3,
        firstName: "Donna",
        lastName: "Wilson",
        email: "donnarwilson@aol.com"
      }
    },
    products: {
      1: {
        id: 1,
        name: "Beats Studio3 Over-Ear Noise Canceling Bluetooth Wireless Headphones",
        brand: "Beats",
        price: 349.99,
        description: "Premium sound with fine-tuned..."
      },
      2: {
        id: 2,
        name: 'Samsung 65" Smart 4K Crystal HDR UHD TV TU7000 Series',
        brand: "Samsung",
        price: 649.99,
        description: "This smart TV unlocks hidden..."
      },
      3: {
        id: 3,
        name: "Tide High Efficiency Liquid Laundry Detergent - Original",
        brand: "Tide",
        price: 12.99,
        description: "Tide's HE Turbo Clean detergents feature..."
      }
    },
    reviews: {
      1: {
        id: 1,
        author_id: 4,
        product_id: 11,
        title: "I love this product",
        body: "this product is amazing",
        rating: 5
      },
      2: {
        id: 2,
        author_id: 7,
        product_id: 17,
        title: "Worst product ever!",
        body: "this product sucks!!!",
        rating: 1
      }
    },
    favorites: {
      1: {
        id: 1,
        user_id: 2,
        product_id: 11
      },
      2: {
        id: 2,
        user_id: 2,
        product_id: 14
      }
    },
    cart_items: {
      1: {
        id: 1,
        user_id: 2,
        product_id: 11,
        quantity: 3
      },
      2: {
        id: 2,
        user_id: 2,
        product_id: 17,
        quantity: 2
      }
    }
  },
  errors: { login: ["Incorrect username/password combination"] },
  session: { currentUserId: 25 }
}
```