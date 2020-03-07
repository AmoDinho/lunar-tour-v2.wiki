# Schema

```
type Listing {
   ID: Int
   coverPhoto: String
   listingName: String
   listingDescription: String
   listingType: String
   listingActivities: String
   specialType: String
   specialAmount: Int
   rating: Int
   guide: Guide
   price: String
   numberOfDays: Int

}

type Guide {
  ID: Int
  Name: String
  Bio: String
}

type Customer {
  name: String
  Surname: String
   country: String
  passportNumber: String
  physioScore: String
}

type Booking {
    ID: String
    bookingDate: String
    size: Int
    bookingTotal: String
    customerEmail: String
    customers: [Customer]

}
```