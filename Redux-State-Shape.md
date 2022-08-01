```
store = {
    session: {
        user: {
            id,
            firstName,
            lastName,
            username,
        }
    },
    spots: {
        spotId: {
            id,
            ownerid,
            address,
            city,
            state,
            country,
            lat,
            lng,
            name,
            description,
            price,
            previewImage,
            createdAt,
            updatedAt,
            avgStarRating,
            numReviews,
        }
    },
    selectedSpot: {
        avgStarRating,
        numReviews,
        spotId: spotInfo,
    },
    reviews: {
        spotId: {
            [
                reviewId: {id, spotId, stars, reviewContent, userId, Images, User, createdAt, updatedAt}
            ]
        }
    },
    images: {
        spotId: [ {url: "image-url"} ]
    }
}
```