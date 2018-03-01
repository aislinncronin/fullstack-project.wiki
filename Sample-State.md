{
  entities: {
    spots: {
      1: {
        id: 1,
        title: "",
        location: "",
        price: 11,
        host_id: 2,
        description: "",
        image_url: "",
        num_guests: 1,
        num_beds: 1,
        num_baths: 1
      },
      etc...
    },

    users: {
      1: {
        id: 11,
        username: "",
        img_url: ""
      },
    },

    bookings : {
       1: {
         id: 1,
         spot_id: 1,
         etc..    
       },
       etc...
  },

  ui: {
    modal: "",
    loading: true/false
  },

  errors: {
    login: [""],
    signup: [""],
    bookingForm: [""]
  },

  session: {
    currentUser: {
      id: 1,
      username: "",
      img_url: ""
    }
  }
}