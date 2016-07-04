Surfbird is utilizing IPC (Inter-Process Communication) channels to transmit data from the backend (node.js application) to the frontend (HTML/CSS/JS website) and vice versa. This page documents the different channels used by the application, as an easy way for other developers to understand what's happening behind the covers.

All channels are prefixed with `surfbird:`

### `surfbird:send:tweet`

Channel to send Tweets.

* **Direction:** Frontend -> Backend
* **Data:** An object containing following keys:
  * _text:_ The text of the tweet (required)
  * _id:_ If this is present, the tweet will be sent as reply to the specified ID (optional)

### `surfbird:send:retweet`

Channel to retweet Tweets.

* **Direction:** Frontend -> Backend
* **Data:** An object containing following keys:
  * _type:_ Can be either `retweet` or `unretweet` (required)
  * _id:_ ID of the Tweet to be (un)retweeted (required)

### `surfbird:send:favorite`

Channel to favorite Tweets.

* **Direction:** Frontend -> Backend
* **Data:** An object containing following keys:
  * _type:_ Can be either `favorite` or `unfavorite` (required)
  * _id:_ ID of the Tweet to be (un)favorited (required)

### `surfbird:send:home-timeline`

Sends a request to initiate the home timeline, filling it up with the 20 most recent Tweets.

* **Direction:** Frontend -> Backend
* **Data:** Nothing.
* **Returns:** 20 most recent Tweets from the home timeline which will be sent to `surfbird:get:tweets`

### `surfbird:send:user`

Sends a request to fetch the data of the currently authenticated user. This also initiates the mention streaming with the provided data.

* **Direction:** Frontend -> Backend
* **Data:** Nothing.
* **Returns:** Twitter user object which will be sent to the frontend over `surfbird:get:user`

```
TODO: add rest of channels
```