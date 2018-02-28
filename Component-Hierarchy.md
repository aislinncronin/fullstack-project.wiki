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

* HomesIndexContainer + HomeIndex
   * route: /homes
   * state: homes
   * Components:
      * HomeIndex
         * homes[:id]
* HomeShowContainer + HomeShow
   * routes: /homes/homeid
   * Components: 
      * HomeShowItem
         * state:home[:id], user[:id]
         
* UserShowContainer + UserShow
   * route: users/:userid
      * Components: 
         * UserShowItem
            * state: user[:id]

* BookFormContainer
   * route: booking/new
   * state: home[:id]

* SessionFormContainer + SessionForm
   * route: session/new OR users/new
   * state: errors.login

* HomesSearchContainer + HomeSearch
   * Components:
      * HomeSearchItem
      * state: from input
   
   
      
