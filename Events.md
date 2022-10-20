Events are an integration point for our "Moments" engagement platform. They allow you to track arbitrary user actions and collect arbitrary contextual information represented by event key-value properties. The event data collected on our servers migh be later used to:
* build segments of recipients for the Flow message campaigns;
* get insights about user behaviour.

Find more info on [Infobip docs](https://www.infobip.com/docs/people/events).

## Standard events
Standard events are enabled for all the Moments users who have Mobile SDK implemented in their mobile app, and you don’t need to perform any additional actions to be able to track them. 
List of standard events:
1. Personalize
2. Depersonalize
3. Install
4. Uninstall
5. App Launch

## Custom events
Custom events are those that you have defined yourself and want to track via Mobile SDK Flutter plugin.

### Create event definition
The Event needs to be first defined on the [Portal](https://portal.infobip.com/people/events/definitions). Once defined on Portal side, it can be accepted by the plugin integrated within your mobile app.
<center><img src="https://raw.githubusercontent.com/wiki/infobip/mobile-messaging-sdk-android/images/EventDefinitionPage.png" alt="Event Definition page on Portal"/></center>

### Submit event
According to this event definition, the resulting event can be initialized within your app as follows:
```dart
let event = {
        "definitionId": "EventExample",
        "properties": {
          "stringAttribute": "string",
          "numberAttribute": 1,
          "dateAttribute": "2020-02-26T09:41:57Z",
          "booleanAttribute": true
        }
      }
```

In order to send the event to the server, you have two options to choose from:

1. Using `submitEventImmediately` API with a callback argument in case you need to immediately send an event to the server:
    ```dart
    InfobipMobilemessaging.submitEventImmediately(event);
    ```

    in this case you have to handle possible connection or server errors, do retries yourself.

2. Using `submitEvent` API without the callback argument:
    ```dart
    InfobipMobilemessaging.submitEvent(event);
    ```

After the successful submission, the new event will appear in the Person screen, under the Events tab:
<center><img src="https://raw.githubusercontent.com/wiki/infobip/mobile-messaging-sdk-android/images/EventTabPerson.png" alt="Person events"/></center>

> ### Notice
> Please note the "App Launch" and "Install" events on the screenshot above - these events are not custom ones but our **internal standard** events, the Mobile Messaging SDK submits them automatically for you. Full list of standard events is: "App Launch", "Install", "Uninstall", "Personalize", "Depersonalize".
