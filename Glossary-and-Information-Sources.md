# **Glossary**
|Term|Definition|
|-------|--------|
|**User** | a consumer (owner or borrower, defined below) in compliance with the intended use of the application. For a more in-depth definition of a user, visit [this](https://techterms.com/definition/enduser) link. _Note: the source defines the term "End User"; we are assuming that "user" and "end user" are interchangeable in this case._|
|**Owner** | a user that possesses a collection of books. Ideally, an owner's intention is to lend their books to other users. A supplementary definition of an owner is provided [here](https://www.merriam-webster.com/dictionary/owner?utm_campaign=sd&utm_medium=serp&utm_source=jsonld).|
|**Borrower** | a user that wishes to acquire a book for a limited period of time from another user in possession of said book. For a supplementary definition, refer to subject 1(a) [here](https://www.merriam-webster.com/dictionary/borrower).|
|**Scan** | any user can scan the [ISBN](https://www.amazon.ca/gp/seller/asin-upc-isbn-info.html) (International Standard Book Number) barcode, typically provided on the back of the book, to retrieve information in relation to said book. A scan will be accomplished by using the integrated camera in the user's smart device. For more information on the usage of barcode scanning visit [this](https://www.scandit.com/utilizing-smartphone-based-barcode-scanning-in-the-enterprise-a-series-of-usage-scenarios/) link.|
|**Borrow Record** | a record which keeps track of the information regarding a book borrowing transaction. This record includes which book is being borrowed, the owner of the book, the borrower of the book, as well as the location and date the initial transaction occurred at. Both the owner and borrower should have a copy of this record. This object also doubles as a pending book request before it is approved|
|**Location** | a location consists of a country, a province or its equivalent (i.e. state, territory, etc.), a city, and an address. Each of these should be consistent with each other, as in the country should contain the province which contains the city which contains the address.|

# **Information Sources**

**Firebase Integration** 

1. [Adding Firebase](https://firebase.google.com/docs/android/setup)

2. [Implementing sign-in feature](https://firebase.google.com/docs/auth/android/firebaseui)

3. [Supplementary article](https://www.raywenderlich.com/5114-firebase-tutorial-for-android-getting-started)

**User Interface**

1. [A link to all UI needs!](https://developer.android.com/guide/topics/ui/)

2. [Creating custom RecyclerView adapter](https://docs.microsoft.com/en-us/xamarin/android/user-interface/layouts/recycler-view/recyclerview-example)

**Scan API Integration**

1. [Barcode scanning](https://code.tutsplus.com/tutorials/android-sdk-create-a-barcode-reader--mobile-17162) (using Zebra Crossing library)

**Geolocation Integration**

1. [Mapbox](https://docs.mapbox.com/android/navigation/overview/)

# **References**

Some UI elements are modelled after renown applications:
1. [Facebook](https://www.facebook.com/)
2. [Instagram](https://www.instagram.com/)

Some interactions between "owner" and "borrower" modelled after:
1. [Airbnb](https://www.airbnb.ca/)
