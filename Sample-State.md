# Sample State

```javascript
{
    entities: {
      users: {
        1: {
          id: 1,
          username: "EpixUserName47",
          cartId: 1,
          wishlistId: 1,
          libraryId: 1
        },
        2: {
          id: 2,
          username: "tusky",
          cartId: 2,
          wishlistId: 1,
          libraryId: 1
        }
      },
      games: {
        1: {
          id: 1,
          title: "From The Depths",
          description: "voxel wartime vehicle creator",
          esrb: "T",
          developer: "Brillant Skies Ltd",
          publisher: "Brillant Skies Ltd",
          price: 24.99,
          releaseDate: "06-07-14"
        },
        2: {
          id: 2,
          title: 'League Of Legends',
          description: "better then doata",
          esrb: "T",
          developer: "RiotGames",
          publisher: "RiotGames",
          price: 0.00,
          releaseDate: "10-27-09"
        }
      }
      libraryGames: {
        1: {
          id: 1,
          gameId: 1,
          owned: true,
        },
        2: {
          id: 2,
          gameId: 2,
          owned: false
        }
      },
      cartItems: {
            1: {
              id: 1,
              gameId: 5
            },
            2: {
              id: 2,
              gameId: 11
            }
          },
    },
    ui: {
      loading: true/false
    },
    errors: {
      session: ["Username already taken", "Password length too short"],
      game: ["Game not found"]
    },
    sessionUser: { id: 15, username: "lion_tamer56" } 
}
```