`{
 entities: {
     listings: {
       1: {
         id: 1,
         description: "nice place by the beach",
         host_id: 1,
         address: "Mykonos, Greece",
         isFurnished: True,
         img_url: 'num1.jpeg'
       },
       2: {
         id: 2,
         description: "peaceful townhome",
         host_id: 2,
         location: "Manchester, Vermont",
         isFurnished: True,
         img_url: 'num2.jpeg'
       },
       3: {
         id: 3,
         description: "City living sublet",
         host_id: 3,
         location: "Boston, Massachusetts",
         isFurnished: False
         img_url: 'num3.jpeg'
       },
       4: {
         id: 4,
         description: "NightLife Galore",
         host_id: 4,
         location: "Barcelona, Spain",
         isFurnished: True,
         img_url: 'num4.jpeg'
       },
     users: {
       1: {
         id: 1,
         first_name: 'cameron',
         last_name: 'farina',
         email: 'cameron@gmail.com',
         img_url: 'camprofile.jpeg'
       }
       2: {
         id: 2,
         first_name: cooper,
         last_name: 'farina',
         email: cooper@gmail.com',
         img_url: 'cooperprofile.jpeg'
       }
       3: {
         id: 3,
         first_name: evan,
         last_name: 'farina',
         email: evan@gmail.com',
         img_url: 'evanprofile.jpeg'
       },
     hosts: {
       1: {
         id: 1,
         user_id: 1,
         listing_location: 'Boston, Massachusetts'
       },
       2: {
         id: 2,
         user_id: 2,
         listing_location: 'Barcelona, Spain'
       },
     bookingSlots: {
       1: {
         id: 1,
         listing_id: 1,
         start_date: 6/3/19,
         end_date: 6/7/19
       }
       2: {
         id: 2,
         listing_id: 3,
         start_date: 9/1/19,
         end_date: 12/31/19
       }
       3: {
         id: 3,
         listing_id: 4,
         start_date: 9/1/19,
         end_date: 10/15/19
       },
     ui: {
       loading: true
     },
     errors: {
       login: ['incorrect username/password combination'],
       homepageForm: ['required sections cannot be blank']
       },
     session: { currentUserId: 3 }
     }
   }
 }
}
`