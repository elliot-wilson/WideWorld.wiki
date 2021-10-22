```js
{
  entities: {
    locations: {
      1: {
        id: 1,
        title: "Cavanal Hill",
        summary: "Known as the \"World's Highest Hill\"",
        address: "Poteau, Oklhaoma",
        description: "Looming above the town of Poteau is a hill with dozens of towers and antennas protruding from its relatively flat top. Take a short drive up and visitors will be rewarded with great views of the surrounding area.",
        initial_author_id: 1
        etc: [...etc.]
      },
      2: {
        id: 2,
        title: "Wyckoff Street Mosaic",
        summary: "Detailed facade of a brownstone in Boerum Hill.",
        address: "108 Wyckoff Street Brooklyn, New York, 11201 United States".
        description: "In 2001, Susan Gardner began attaching things to the facade of her three-story brownstone in Boerum Hill. Incorporating anything from shells and buttons to broken cups and old CDs, Gardner’s growing mosaic became an icon of the neighborhood."
        initial_author_id: 2
      },
    },
    users: {
      1: {
        id: 1,
        username: "ElliotWilson",       
      },
      2: {
        id: 2,
        username: "Evan-Leon",
      }
    },
    locationEditors: {
        1: {
           id: 1, 
           locationId: 1,
           editorId: 3
        }
        2: {
           id: 2, 
           locationId: 1,
           editorId: 2
        }
        3: {
           id: 3, 
           locationId: 2,
           editorId: 1
        }
    },
    locationVisits: {
      1: {
        id: 1,
        locationId: 1,
        visitorId, 2
      }
    },
    locationWantToVisits {
      1: {
        id: 1,
        locationId: 1,
        visitorId: 1
      }
    },
    userLocationLists {
      3: {
        id: 3,
        title: "My favorite places in eastern Oklahoma"
        authorID: 1
      }
    },
    locationlistings {
      1: {
        id: 1,
        locationId: 1,
        listId: 3
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    locationForm: ["Please fill out all required fields"],
  },
  session: { currentUserId: 2 }
}
```