```
store={
  session: {
    id,
    username,
    email,
    firstName,
    lastName,
  }

  spots: {
    id,
    ownerId,
    address,
    city,
    state,
    country,
    lat,
    lng,
    name,
    description,
    price,
    createdAt,
    avgRating,
    previewImage,
    Images: {
      id,
      imageableId,
      url
    },
    Owner: {
     id,
     firstName,
     lastName 
    },

  reviews: {
    id,
    userId,
    spotId,
    review,
    stars,
    createdAt,
    updatedAt,
    User: {
      id,
      firstName,
      lastName
    }  
  }
}
  
```