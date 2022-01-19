```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         listings: {1, 2},
         rentals: {}
      },
      2: {
         id: 2,
         username: "Billy",
         listings: {},
         rentals: {1, 2}
      }
   },
   surfboards: {
      1: {
         id: 1,
         description: "This board is great for catching barrels",
         image: "",
         size: 6,
         location: "Oahu"
         ownerId: 1
      },
      2: {
         id: 1,
         description: "This board is great for just cruising around",
         image: "",
         size: 11,
         location: "Oahu"
         ownerId: 1
      }
   },
   rentals: {
      1: {
         id: 1,
         date: "2022-01-20",
         surfboardId: 1,
         userId: 2
      },
      2: {
         id: 2,
         date: "2022-01-30",
         surfboardId: 2,
         userId: 2
      }
   }
}