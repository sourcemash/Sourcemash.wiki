BaseURL: infovour.com/api/v1/

Resources:
* /users - Users
 * Create User: /create - {email, description...}  [POST]
 * Edit User: /update - {email, description...}  [PUT]
 * Delete User: /destroy - {user_id}  [DELETE]
 * Show User (Includes list of subscribed feeds): /show - {user_id}  [GET]
* /subscriptions - Subscriptions
 * Subscribe: /create - {feed_id...} [POST]
 * Unsubscribe: /destroy - {feed_id...} [DELETE]
* /feeds - Feeds
 * Show All Feeds: / - {} [GET]
 * Show Feed (Includes feed's articles): {feed_id}/ [GET]
 * Show Subscribers: {feed_id}/subscribers [GET]
 * Subscribe: {feed_id}/subscribers [POST]
 * Unsubscribe: {feed_id}/subscribers [DELETE]
* /articles - Articles
 * Show Article: /show - {article_id} [GET]

Misc. Endpoints:
* Login
* Logout