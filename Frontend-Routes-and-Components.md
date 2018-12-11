Frontend Routes and Components 
* `Root`
    * `App`
        * `NavBar`
        * ( Main Component Here )
        * `Footer`

Rendered between App and Footer
* `/`
    * `Splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/homes`
    * `HomeIndex`
        * `HomeIndexItem`
        * `Map`
* `/homes/new`
    * `HomeForm`
* `/homes/:homeId`
    * `HomeShow`
        * `Booking`
        * `Map`
        * `Reviews`
            * `ReviewItem`
* `/homes/:homeId/edit`
    * `HomeForm`
* `/bookings`
    * `BookingIndex`
        * `BookingIndexItem`
        * `BookingForm`

