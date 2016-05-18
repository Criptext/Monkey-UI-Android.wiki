In a chat application, there are certain interactions that must occur between the adapter and your activity. `MonkeyActivity` has a few public methods that make this easier for you. 

## Adding new messages

It is expected in a chat application to send and receive new messages in real time. These new messages have to be added to the `RecyclerView` at the bottom. When this happens, the `RecyclerView` should smoothly scroll to reveal the new message only if the user is already of the bottom. Scrolling to the new message when the user is browsing through the older messages is bad interaction. `MonkeyKit` already implements this functionality for you with the `smoothlyAddNewItem` method. 

## Adding older messages

Conversations can quickly grow to thousands of messages. Loading all messages everytime the user opens your app is a huge waste and could potentially increase your app's startup time, which would lead to the user having a poor experience. Messages should be loaded in pages, starting with the most recent ones. When the user scrolls to the end, the next page with older messages should be immediately loaded, and the user should be notified that these messages are currently being loaded. Messages should not load too quickly because inserting messages abruptly while the user is scrolling may lead to a confusing experience. There needs to be a minimum loading time to wait for the user to stop scrolling.

`MonkeyAdapter` makes loading older messages easy. It has a boolean variable called `hasReachedEnd` which when false, will make sure that there is a "loading more messages" view at the end of the messages list. When this view is displayed, a `ChatActivity` method named `onLoadMoreData` is called. In this callback, implemented in your activity, you should load your messages asynchronously. When you are done loading, you can call `addOldMessages` in `MonkeyAdapter` to add the messages and update the `hasReachedEnd` variable. 

The minimum loading time that `MonkeyAdapter` uses by default is 500 ms. You can change this by setting the variable `messageLoadTime`.
