### Root
* App
   *  Nav Bar
   *  Main Page
   *  Footer

* Nav Bar
   * HomeButtonContainer + HomeButtons
   * SearchBar
   * SessionButtonContainer + SessionButtons
      * state: session

* SpotsIndexContainer + SpotsIndex
   * route: /spots
   * state: spots
   * Components:
      * SpotIndex
         * spots[:id]
* SpotShowContainer + SpotShow
   * routes: /spots/spotid
   * Components: 
      * SpotShowItem
         * state:spot[:id], user[:id]
         
* UserShowContainer + UserShow
   * route: users/:userid
      * Components: 
         * UserShowItem
            * state: user[:id]

* BookingFormContainer
   * route: booking/new
   * state: home[:id]

* SessionFormContainer + SessionForm
   * route: session/new OR users/new
   * state: errors.login

* SpotsSearchContainer + SpotSearch
   * Components:
      * SpotSearchItem
      * state: from input

* ReviewsFormContainer + ReviewForm
   * route: reviews/:spotid
   * state: home[:id]

   
      
