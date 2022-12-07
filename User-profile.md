Infobip platform creates an empty user profile as soon as device registers on the platform. You can enrich this user profile using the SDK APIs. Example below explains how to set `firstName`, `lastName`, `email` and `phoneNumber`:
```dart
UserData user = UserData(
    firstName: 'John',
    lastName: 'Doe',
    phones: ['79210000000'],
    emails: ['john.doe@infobip.com']
)

InfobipMobilemessaging.saveUser(user);
```

Afterwards you should be able to find this user profile at [Infobip Portal](https://portal.infobip.com/people/people) using for example the `phoneNumber` provided via the SDK:

<center><img src="images/SearchPerson.png" alt="Searching for user profile"></center>

Then you can click on that user in order to see the user profile. You should see your `firstName` and `lastName` there as well as `phoneNumber` and `email` under "Contact Information" tab.

<center><img src="images/UserProfile.png" alt="User profile"></center>

You can find more details about further profiling and at [Users and installations](Users-and-installations).