# Frontend Routes

* `/` - homepage


* `/sign-in` - sign-in page
    * `SessionForm`
* `/signup` - sign-up page
    * `SessionForm`

## Location Pages
* `/locations/:locationId` - location profile
    * `LocationDisplayContainer` - high-level component that pulls in all location info

        * `LocationHeaderContainer` - displays title/tagline
            * `LocationHeader`
            * `LocationVisitButtons`

        * `LocationPictureContainer` - displays pictures

        * `LocationDetailsContainer` - displays full text description and sidebar details (e.g. address)
            * `LocationDetailsDescription`
            * `LocationDetailsSidebar`


* `/location/new` - add location
    * `LocationForm`
* `/location/:locationId/edit` - edit location
    * `LocationForm`

## User Pages
* `/users/:userId` - user profile

    * `ProfileSidebar` - displays general profile info ('joined in 2018')

    * `HighlightedPlacesContainer` - displays places associated with the profile

        * `HighlightedPlacesMap` - map of places
        * `HighlightedPlacesIndex` - index of places
            * `HighlightedPlacesIndexItem` - individual place in index


* `/users/:userId/lists` - user's lists
* `/users/:userId/lists/:listId` - specific list