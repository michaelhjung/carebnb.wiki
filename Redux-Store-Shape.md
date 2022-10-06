```js
store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData
      }
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData
      }
    }
  },
  bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        }
      }
    },
    spot: {
      [bookingId]: {
        bookingData
      }
    }
  },
  reviews: {
    user: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        },
        ReviewImages: [imagesData],
      },
    },
    spot: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        ReviewImages: [imagesData],
      },
    },
  },
};
```