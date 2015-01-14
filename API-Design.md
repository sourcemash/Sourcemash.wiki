BaseURL: infovour.com/api/v1/

Resources:
* /users - Users
 * Create User: /create - {email, description...}  [POST]
 * Edit User: /update - {email, description...}  [POST]
 * Delete User: /destroy - {user_id}  [POST]
 * Show User: /show - {user_id}  [GET] (Includes list of subscribed feeds)
* /subscriptions - Subscriptions
 * Subscribe: /create - {feed_id...} [POST]
 * Unsubscribe: /destroy - {feed_id...} [POST]
* /feeds - Feeds
 * Show Feed: /show - {feed_id} [GET] (Includes feed's articles)
 * Show Subscribers: /subscribers - {feed_id} [GET]
 * Search Feeds: /search - {query} [GET]
* /articles - Articles
 * Show Article: /show - {article_id} [GET]

Misc. Endpoints:
* Login
* Logout