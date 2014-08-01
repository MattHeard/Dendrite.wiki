# Notifications

## Use case 1

1. Alice logs in to Dendrite.
2. Alice starts a new story and saves the first page. It is saved as page *1a*.
3. Bob logs in to Dendrite.
4. Bob clicks the link to Alice's story and is directed to page *1a*.
5. Bob clicks on one of the unwritten options on *1a*.
6. Bob saves the second page. It is saved as page *2a*.
7. When the page saves, a "story extended" event is triggered.
8. The "story extended" event triggers a notification for all authors of pages in the ancestry of the new page *2a*. In this case, only *1a* is an ancestor of *2a*, so only one notification is triggered.
9. For each new notification, the notification determines whether the user is online.
10. Because Alice is online, a notification appears on her screen.

## Architecture questions

1. How are events represented? Is the separation of the event from the notification redundant?

2. How are notifications represented? The notifications need to exist at the datastore level rather than the session level, because a user will still want a notification to be available (or sent via email) when the user is logged off.

3. What data does a notification contain? For example, a "page loved" notification would contain:

  a. the loving user's username,

  b. the loving user's ID,

  c. the loved page's ID, and

  d. the name of the page's story.

## To do

1. When a user loves a page, save a Notification object in the datastore with the page ID.