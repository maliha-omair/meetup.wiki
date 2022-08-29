```
{
  session: {
    user:{
      id,
      firstName,
      lastName,
      email,
      memberSince,
      token,
    }
  },
  group:{
    group:{
      id,
      organizerId,
      name,
      about,
      type,
      'private',
      city,
      state,
      createdAt,
      updatedAt,
      numMembers,
      Images: [{
        id,
        groupId,
        url
      }]
    },   
    groups:[{
      id,
      organizerId,
      name,
      about,
      type,
      'private',
      city,
      state,
      createdAt,
      updatedAt,
      numMembers,
      Images: [{
        id,
        groupId,
        url
      }]
    }]   
}  

event: {
    events: [
      {
        id,
        groupId,
        venueId,
        name,
        description,
        type,
        capacity,
        price,
        startDate,
        endDate,
        createdAt,
        updatedAt,
        numAttending,
        Images: [
          {
            id,
            groupId,
            url,
          }
        ],
        Group: {
          id,
          name,
          city,
          state,
          organizerId,
          Organizer: {
            id,
            firstName,
            lastName,
          }
        },
        Venue: {
          id,
          city,
          state, 
        }
      }
    ]
  }
  event: 
    {
      id,
      groupId,
      venueId,
      name,
      description,
      type,
      capacity,
      price,
      startDate,
      endDate,
      createdAt,
      updatedAt,
      numAttending,
        Images: [
          {
            id,
            groupId,
            url
          }
        ],
        Group: {
          id,
          name,
          city,
          state,
          organizerId,
          Organizer: {
            id,
            firstName,
            lastName
          }
        },
        Venue: {
          id,
          city,
          state
        }
      }    
  }
}


``` 