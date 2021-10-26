# Frontend Routes

* `/` - homepage

* `/sign-in` - sign-in page
    * `SessionForm`
* `/signup` - sign-up page
    * `SessionForm`

* `/locations/:id` - location profile
    * `LocationDisplayContainer`
        * `LocationHeaderContainer`
            * `LocationHeader`
            * `LocationVisitButtons`
        * `LocationPictureContainer`
        * `LocationDetailsContainer`
            * `LocationDetailsDescription`
            * `LocationDetailsSidebar`

* `/places/new` - add location
    `LocationForm`
* `/places/:id/edit` - edit location
    `LocationForm`

* `/users/:id` - user profile
    * `ProfileSidebar`
    * `HighlightedPlacesContainer`
        * `HighlightedPlacesMap`
        * `HighlightedPlacesIndex`
            * `HighlightedPlacesIndexItem`

* `/users/:id/lists` - user's lists
* `/users/:id/lists/:listid` - specific list