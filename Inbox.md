Inbox allows you to communicate with all active mobile users without dependency on possible poor push deliverability or users not paying attention to their push notifications.

> ### Notice
> Method for fetching the inbox uses authorization. Secure authorization is required for production applications. Read about the details of inbox authorization in the [Inbox authorization](Inbox-authorization)

## Installing Inbox components

Since Flutter version [5.0.0](https://github.com/infobip/mobile-messaging-flutter-plugin/releases/tag/5.0.0) Inbox is supported by default.

## Fetching Inbox messages

Inbox messages can be fetched _only_ by personalized users (learn more about personalization [here](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Users-and-installations#personalization-external-user-id-emails-and-phone-numbers)). It is important to mention that only personalization by External User Id is supported, however, since this Id can be any meaningful string, you can specify a unique users Phone number or Email as an External User Id but keep in mind that this is the case-sensitive data.

Mobile Messaging Inbox SDK provides API for fetching messages.

The Inbox model classes aren't exported by `infobip_mobilemessaging.dart`, so the examples on this page need the following imports:
```dart
import 'dart:developer'; // log
import 'package:flutter/services.dart'; // PlatformException
import 'package:infobip_mobilemessaging/infobip_mobilemessaging.dart';
import 'package:infobip_mobilemessaging/models/inbox/filter_options.dart';
import 'package:infobip_mobilemessaging/models/inbox/inbox.dart';
import 'package:infobip_mobilemessaging/models/inbox/inbox_message.dart';
```

This API requires a securely signed JWT (JSON Web Token encoded in Base64 format) in order to pass authentication on Infobip's server side ([See how to generate JWT](Inbox-authorization)). In order to enable this API, generate JSON Web Token (JWT) for inbox at App Profile configuration page by navigating to "JWT private keys for mobile app inbox" and press "Generate key".

```dart
    Inbox inbox = await InfobipMobilemessaging.fetchInboxMessages(
        '<# token - your JWT in Base64 #>', 
        '<# externalUserId - some user Id #>', 
        FilterOptions(), // for more details about this field visit Filtering options section below
        );
```

For Sandbox App Profiles we also provide API that does not require user to be authenticated (uses application code based authorization):

```dart
    Inbox inbox = await InfobipMobilemessaging.fetchInboxMessagesWithoutToken(
        '<# externalUserId - some user Id #>', 
        FilterOptions(), // filterOptions
        );
```

This API has no additional requirements authorization and simple to use, but can be used only for testing and demo purposes. In order to enable this API for your App Profile choose the "Application code" radio button in "Inbox authorization type" section on your [App Profile's configuration page](https://portal.infobip.com/apps/mam/profiles).

### Registration readiness

Fetching and deleting Inbox messages require a push registration, for both JWT and Application code authorization. Initializing the plugin alone doesn't mean the registration has completed. Until it does, these calls fail without sending a request, with `e.code == '20006'` (see [Server errors](Server-errors#inbox-apis)). The plugin doesn't queue the Inbox call, so retry it after the [registrationUpdated](Library-events) event.

### Structure of response data

As a return for a call to `fetchInboxMessages` or `fetchInboxMessagesWithoutToken` you will get a JSON object with the following structure:
```json
    {
      "messages": "<# list of messages #>",
      "countTotal":1,
      "countUnread":0,
      "countTotalFiltered":1,
      "countUnreadFiltered":0,
      "nextCursor":"<# opaque cursor for the next page, null when no further page is available #>"
  }
```

In addition to the list of messages, the API response includes the following fields:
`countTotal`, `countUnread`, `countTotalFiltered`, `countUnreadFiltered` and `nextCursor`. `inbox.nextCursor` is a cursor for fetching the next page, or `null` when no further page is available, see [Pagination](#pagination).

You can access fields in response as:
```dart
    Inbox inbox = await InfobipMobilemessaging.fetchInboxMessages(
        '<# token - your JWT in Base64 #>',
        '<# externalUserId - some user Id #>',
        FilterOptions());

    var messages = inbox.messages ?? [];
    if (messages.isNotEmpty) {
        log('Inbox has ${inbox.countTotal} messages, first message has ${messages[0].topic} topic');
        log('Filtered total: ${inbox.countTotalFiltered}, filtered unread: ${inbox.countUnreadFiltered}');
    }
    log('Next page cursor: ${inbox.nextCursor}'); // null when no further page is available
```


### Possible errors responses

You need to be very cautious about the Infobip server response when fetching users messages using JWT token based authorization.

Failed calls throw a `PlatformException`. Its `code` is a string, such as `'UNAUTHORIZED'`, `'ACCESS_TOKEN_MISSING'`, `'INVALID_CURSOR'` or `'20013'`. The most common Inbox error codes are listed in [Server errors](Server-errors#inbox-apis), including `'INBOX_ERROR'` (Android) and `'invalidInbox'` (iOS) for calls the plugin itself can't make, for example when the arguments can't be read. A `MissingPluginException` is thrown instead if the native plugin isn't registered.

#### "UNAUTHORIZED"

There are many reasons why you might get "UNAUTHORIZED" error response from Infobip backend. For security reasons, we don't disclose any details about the error, so you need to be even more cautious. One of the most common reasons for that error are:
- Expiration of the JWT token. You always have to use "fresh" token and reissue the new one in case of expiration happened or is about to happen.
- Invalid JWT token payload (missing mandatory claims or headers, typos).
- Wrong Application Code that is used to generate the JWT token. It's easy to make mistake when you have multiple App Profiles.
- Invalid secret key used for signing (a typo occurred or the key could have been revoked by you/your colleagues on [App Profile page](https://portal.infobip.com/apps/mam/profiles)).

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Inbox-authorization).

The following example demonstrates, how you can recognize and handle the "UNAUTHORIZED" error:

```dart
    try {
        Inbox inbox = await InfobipMobilemessaging.fetchInboxMessages(
                '<# token - your JWT in Base64 #>',
                '<# externalUserId - some user Id #>',
                FilterOptions());
    } on PlatformException catch (e) {
        if (e.code == 'UNAUTHORIZED') {
            //TODO: I'm pretty sure the JWT token payload is correct here,
            // it's just the token got expired,
            // I will call my backend to reissue the fresh token for me and try again.")            
        }
    }
```

#### "ACCESS_TOKEN_MISSING"

Another error response that you might face is "ACCESS_TOKEN_MISSING". This error means that in your [App Profile page](https://portal.infobip.com/apps/mam/profiles) it has been set up to use "JSON Web Token (JWT)" for Inbox authorization, thus in your mobile app, you need to switch to the JWT token based Inbox API:
use `InfobipMobilemessaging.fetchInboxMessages(...)` instead of `InfobipMobilemessaging.fetchInboxMessagesWithoutToken(...)`.

This code is returned when fetching. When deleting, the same misconfiguration is reported as `'UNAUTHORIZED'`.

The complete information about the JWT token requirements and implementation details can be found [here](https://github.com/infobip/mobile-messaging-flutter-plugin/wiki/Inbox-authorization).

### Filtering options

You can specify the following filtering options to fetch Inbox messages. Expected date format is `yyyy-MM-dd'T'HH:mm:ssZ`:
- filtering by particular time interval to get messages with `sendDateTime` greater than or equal `MobileInboxFilterOptions.fromDateTime` and less than `MobileInboxFilterOptions.toDateTime`. By default or in case of `null`, filter by date/time is not applied. For example the following `fetchInboxMessages` call would return Inbox messages sent for one day:

```dart
    var filterOptions = FilterOptions(
        fromDateTime: DateTime(2024, 03, 13, 0, 0, 0),
        toDateTime: DateTime(2024, 03, 15, 0, 0, 0),
        topic: null,
        topics: null,
        limit: null,
    );
    
    var inbox = await InfobipMobilemessaging.fetchInboxMessages(
        '<# token - your JWT in Base64 #>',
        '<# externalUserId - some user Id #>',
        filterOptions);
```

- filtering by a specific topic can be handy if you have a specific UI/UX approach to separate messages by different topics. By default or in case of `null`, filter by topic is not applied. Use either `topic` or `topics`. If `topic` is not `null`, it takes precedence and `topics` is ignored, including for cursor validation.

```dart
    var filterOptions = FilterOptions(
      fromDateTime: null,
      toDateTime: null,
      topic: 'myPromoTopic',
      topics: null,
      limit: null,
    );

    var inbox = await InfobipMobilemessaging.fetchInboxMessages(
        '<# token - your JWT in Base64 #>',
        '<# externalUserId - some user Id #>',
        filterOptions);
```

- filtering by multiple topics can be handy if you have a specific UI/UX approach to show messages from multiple topics in the same place. This mode applies only when `topic` is `null`. A `null` or empty `topics` list applies no topic filter. Use the singular `topic` for server-side filtering and cursor pagination.

```dart
    var filterOptions = FilterOptions(
      fromDateTime: null,
      toDateTime: null,
      topic: null,
      topics: ['myPromoTopic', 'myOffersTopic'],
      limit: null,
    );

    var inbox = await InfobipMobilemessaging.fetchInboxMessages(
        '<# token - your JWT in Base64 #>',
        '<# externalUserId - some user Id #>',
        filterOptions);
```

> Important: When `topic` is `null`, any nonempty `topics` list, even one with a single topic, is filtered on the device: the SDK requests up to 1000 messages from the server (with a limit of 1000) and filters that batch locally. Messages beyond that batch are not returned and can't be reached with pagination, and the filtered counters describe matches in that batch only. A positive `limit` applies to the total number of matching messages returned, not per topic; a `null`, zero or negative `limit` doesn't truncate them.

- limiting the maximum number of messages that will be returned by Infobip server. With no topic filter or with the singular `topic`, the server returns 20 messages as maximum when `limit` is `null`. A `limit` of 0 fetches only the counters, without messages. Together with `cursor` it is used to fetch the inbox page by page, see [Pagination](#pagination). With a `topics` list, `limit` applies after filtering on the device instead, as described in the note above.

- `cursor` - the `nextCursor` value returned by the previous fetch, used to fetch the next page. By default, or in case of `null`, an empty or a whitespace-only cursor, the first page is fetched.

### Pagination

Available starting with plugin version [10.5.0](https://github.com/infobip/mobile-messaging-flutter-plugin/releases/tag/10.5.0).

Inbox messages can be fetched page by page using cursor pagination. `inbox.nextCursor` is a cursor for fetching the next page, or `null` when no further page is available. To fetch the next (older) page, pass it as `cursor` in `FilterOptions` together with the **same** `topic`, `fromDateTime` and `toDateTime` used for the previous page. `limit` may change between pages.

The following listing shows how to fetch the whole inbox by chunks of 10 messages, from the most recent to the oldest:

```dart
    var inboxMessages = <InboxMessage>[];
    var fetchedIds = <String>{};
    String? cursor; // null fetches the first page

    do {
      var inbox = await InfobipMobilemessaging.fetchInboxMessages(
          '<# token - your JWT in Base64 #>',
          '<# externalUserId - some user Id #>',
          FilterOptions(limit: 10, cursor: cursor));
      // skip messages already fetched with a previous page
      inboxMessages.addAll((inbox.messages ?? []).where((message) => fetchedIds.add(message.messageId)));
      cursor = inbox.nextCursor; // or store it and fetch the next page when user scrolls to the end of the list
    } while (cursor != null);
```

Things to keep in mind:
- Treat the cursor as an opaque string: don't parse or construct it. A `null`, empty or whitespace-only cursor requests the first page.
- A cursor belongs to the filters it was returned with. A malformed cursor, or one reused with a different `topic`, `fromDateTime` or `toDateTime`, fails with error code `'INVALID_CURSOR'`. Start again without a `cursor` whenever the user or the filters change, or when `'INVALID_CURSOR'` is received.
- The cursor marks a position in the current Inbox, not a frozen snapshot. Between pages messages may expire and the counters may change, so de-duplicate messages by `messageId` when appending pages, as in the example above.
- `countTotal` and `countUnread` describe the whole Inbox. With no topic filter or with the singular `topic`, `countTotalFiltered` and `countUnreadFiltered`, when present, describe the whole filtered result. These counters don't depend on the `cursor` or the `limit`. With `topics` filtering, the filtered counters describe matches in the fetched batch of up to 1000 messages, before a positive `limit` is applied.
- `inbox.nextCursor` is `null` on the last page, and also when pagination isn't available: with `topics` filtering (any nonempty `topics` list when `topic` is `null`), with a `limit` of 0, or with older backend versions without cursor support.
- When `topic` is `null`, passing a nonblank `cursor` together with a nonempty `topics` list fails without sending a request, with error code `'20013'` (see [Server errors](Server-errors#inbox-apis)). A blank cursor is treated as no cursor, so `topics` filtering still applies. Use the singular `topic` to paginate messages of one topic.

> Existing integrations that do not pass `cursor` keep working unchanged and receive the first page of messages.

## Marking Inbox messages as seen/read

You can mark Inbox messages as seen/read using the following API:
```dart
    var messageIds = ['messageId_1', 'messageId_2', 'messageId_3']; //list of message Ids that you consider as seen by the end user
    
    InfobipMobilemessaging.setInboxMessagesSeen(
       '<# externalUserId - some user Id #>',
       messageIds);
```

## Deleting Inbox messages

Available starting with plugin version [10.5.0](https://github.com/infobip/mobile-messaging-flutter-plugin/releases/tag/10.5.0).

You can delete one or more Inbox messages using the following API. Deletion uses the same authorization as fetching: pass the same JWT you use for `fetchInboxMessages`:
```dart
    var messageIds = ['messageId_1', 'messageId_2']; //list of message Ids to delete, pass a single-element list to delete one message

    await InfobipMobilemessaging.deleteInboxMessages(
       '<# token - your JWT in Base64 #>',
       '<# externalUserId - some user Id #>',
       messageIds);
```

For Sandbox App Profiles that use Application code based authorization, use:
```dart
    await InfobipMobilemessaging.deleteInboxMessagesWithoutToken(
       '<# externalUserId - some user Id #>',
       messageIds);
```

Message Ids are the `messageId` values of messages returned by `fetchInboxMessages` or `fetchInboxMessagesWithoutToken`.

Delete at most 100 message Ids per call, duplicates included: the server counts every supplied Id. The plugin sends the list as is and doesn't split it, so split larger selections into calls of at most 100 Ids. Larger requests are rejected with `e.code == 'BAD_REQUEST'`.

### Success and error semantics

- The returned `Future` completes when the server accepted the deletion.
- Deletion is idempotent: messages that are missing or already deleted are treated as successfully deleted, so a failed call can safely be retried with the same message Ids.
- A fetch made right after a deletion may still briefly return the deleted messages and previous counters until the deletion becomes visible everywhere, so remove deleted messages from your UI when the `Future` completes instead of refetching immediately. Pages fetched shortly afterwards, including next pages of the same list, may also still contain them, so keep the deleted message Ids for a while and filter them out of fetched messages. Counters are updated by the server: you can adjust them locally for immediate feedback, but treat the counters of a later fetch as authoritative and replace local adjustments with them.
- Failures throw a `PlatformException`, the same as for [fetching](#possible-errors-responses). Invalid arguments - blank token, blank `externalUserId`, empty `messageIds` list or blank message Id - are rejected without sending a request, with `e.code == '20013'`. Server errors are reported with their server code in `e.code`, for example:
    - `'UNAUTHORIZED'` - missing, invalid or expired JWT, or Application code authorization used for an App Profile that requires JWT.
    - `'FORBIDDEN'` - the JWT doesn't belong to the given `externalUserId`, or the credentials don't belong to this application.
    - `'TOO_MANY_REQUESTS'` - rate limit exceeded, retry later with backoff.
    - server errors (5xx) - retry the same call with backoff. Retrying is safe even if the messages were already deleted.

  See [Server errors](Server-errors#inbox-apis) for the most common Inbox error codes.
- Deletion requires a push registration, see [Registration readiness](#registration-readiness).

```dart
    try {
      await InfobipMobilemessaging.deleteInboxMessages(
          '<# token - your JWT in Base64 #>',
          '<# externalUserId - some user Id #>',
          messageIds);
      // remove the messages from your UI
    } on PlatformException catch (e) {
      if (e.code == 'UNAUTHORIZED') {
        // reissue the JWT and try again
      }
    }
```
