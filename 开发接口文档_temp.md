
# 客户端-服务端 交互接口API


客户端-服务端API提供简单轻量的接口来让客户端发送消息、控制房间和同步对话记录。它既支持不保存状态的轻量级客户端(lightweight clients)，也支持本地持久化完整服务端状态副本的重量级客户端(heavyweight clients)。 

目录

* [1   Changelog](https://matrix.org/docs/spec/client_server/r0.6.1#changelog)
  * [1.1   Other versions of this specification](https://matrix.org/docs/spec/client_server/r0.6.1#other-versions-of-this-specification)
* [2   API Standards](https://matrix.org/docs/spec/client_server/r0.6.1#api-standards)
  * [2.1   GET /\_matrix/client/versions](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-versions)
* [3   Web Browser Clients](https://matrix.org/docs/spec/client_server/r0.6.1#web-browser-clients)
* [4   Server Discovery](https://matrix.org/docs/spec/client_server/r0.6.1#server-discovery)
  * [4.1   Well-known URI](https://matrix.org/docs/spec/client_server/r0.6.1#well-known-uri)
    * [4.1.1   GET /.well-known/matrix/client](https://matrix.org/docs/spec/client_server/r0.6.1#get-well-known-matrix-client)
* [5   Client Authentication](https://matrix.org/docs/spec/client_server/r0.6.1#client-authentication)
  * [5.1   Using access tokens](https://matrix.org/docs/spec/client_server/r0.6.1#using-access-tokens)
  * [5.2   Relationship between access tokens and devices](https://matrix.org/docs/spec/client_server/r0.6.1#relationship-between-access-tokens-and-devices)
  * [5.3   Soft logout](https://matrix.org/docs/spec/client_server/r0.6.1#soft-logout)
  * [5.4   User-Interactive Authentication API](https://matrix.org/docs/spec/client_server/r0.6.1#user-interactive-authentication-api)
    * [5.4.1   Overview](https://matrix.org/docs/spec/client_server/r0.6.1#overview)
    * [5.4.2   User-interactive API in the REST API](https://matrix.org/docs/spec/client_server/r0.6.1#user-interactive-api-in-the-rest-api)
    * [5.4.3   Example](https://matrix.org/docs/spec/client_server/r0.6.1#example)
    * [5.4.4   Authentication types](https://matrix.org/docs/spec/client_server/r0.6.1#authentication-types)
      * [5.4.4.1   Password-based](https://matrix.org/docs/spec/client_server/r0.6.1#password-based)
      * [5.4.4.2   Google ReCaptcha](https://matrix.org/docs/spec/client_server/r0.6.1#google-recaptcha)
      * [5.4.4.3   Token-based](https://matrix.org/docs/spec/client_server/r0.6.1#token-based)
      * [5.4.4.4   OAuth2-based](https://matrix.org/docs/spec/client_server/r0.6.1#oauth2-based)
      * [5.4.4.5   Single Sign-On](https://matrix.org/docs/spec/client_server/r0.6.1#single-sign-on)
      * [5.4.4.6   Email-based \(identity / homeserver\)](https://matrix.org/docs/spec/client_server/r0.6.1#email-based-identity-homeserver)
      * [5.4.4.7   Phone number/MSISDN-based \(identity / homeserver\)](https://matrix.org/docs/spec/client_server/r0.6.1#phone-number-msisdn-based-identity-homeserver)
      * [5.4.4.8   Dummy Auth](https://matrix.org/docs/spec/client_server/r0.6.1#dummy-auth)
    * [5.4.5   Fallback](https://matrix.org/docs/spec/client_server/r0.6.1#fallback)
      * [5.4.5.1   Example](https://matrix.org/docs/spec/client_server/r0.6.1#id22)
    * [5.4.6   Identifier types](https://matrix.org/docs/spec/client_server/r0.6.1#identifier-types)
      * [5.4.6.1   Matrix User ID](https://matrix.org/docs/spec/client_server/r0.6.1#matrix-user-id)
      * [5.4.6.2   Third-party ID](https://matrix.org/docs/spec/client_server/r0.6.1#third-party-id)
      * [5.4.6.3   Phone number](https://matrix.org/docs/spec/client_server/r0.6.1#phone-number)
  * [5.5   Login](https://matrix.org/docs/spec/client_server/r0.6.1#login)
    * [5.5.1   GET /\_matrix/client/r0/login](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-login)
    * [5.5.2   POST /\_matrix/client/r0/login](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-login)
    * [5.5.3   POST /\_matrix/client/r0/logout](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-logout)
    * [5.5.4   POST /\_matrix/client/r0/logout/all](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-logout-all)
    * [5.5.5   Login Fallback](https://matrix.org/docs/spec/client_server/r0.6.1#login-fallback)
  * [5.6   Account registration and management](https://matrix.org/docs/spec/client_server/r0.6.1#account-registration-and-management)
    * [5.6.1   POST /\_matrix/client/r0/register](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-register)
    * [5.6.2   POST /\_matrix/client/r0/register/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-register-email-requesttoken)
    * [5.6.3   POST /\_matrix/client/r0/register/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-register-msisdn-requesttoken)
    * [5.6.4   POST /\_matrix/client/r0/account/password](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-password)
    * [5.6.5   POST /\_matrix/client/r0/account/password/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-password-email-requesttoken)
    * [5.6.6   POST /\_matrix/client/r0/account/password/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-password-msisdn-requesttoken)
    * [5.6.7   POST /\_matrix/client/r0/account/deactivate](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-deactivate)
    * [5.6.8   GET /\_matrix/client/r0/register/available](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-register-available)
    * [5.6.9   Notes on password management](https://matrix.org/docs/spec/client_server/r0.6.1#notes-on-password-management)
  * [5.7   Adding Account Administrative Contact Information](https://matrix.org/docs/spec/client_server/r0.6.1#adding-account-administrative-contact-information)
    * [5.7.1   GET /\_matrix/client/r0/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-account-3pid)
    * [5.7.2   Deprecated: POST /\_matrix/client/r0/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#deprecated-post-matrix-client-r0-account-3pid)
    * [5.7.3   POST /\_matrix/client/r0/account/3pid/add](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid-add)
    * [5.7.4   POST /\_matrix/client/r0/account/3pid/bind](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid-bind)
    * [5.7.5   POST /\_matrix/client/r0/account/3pid/delete](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid-delete)
    * [5.7.6   POST /\_matrix/client/r0/account/3pid/unbind](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid-unbind)
    * [5.7.7   POST /\_matrix/client/r0/account/3pid/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid-email-requesttoken)
    * [5.7.8   POST /\_matrix/client/r0/account/3pid/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid-msisdn-requesttoken)
  * [5.8   Current account information](https://matrix.org/docs/spec/client_server/r0.6.1#current-account-information)
    * [5.8.1   GET /\_matrix/client/r0/account/whoami](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-account-whoami)
    * [5.8.2   Notes on identity servers](https://matrix.org/docs/spec/client_server/r0.6.1#notes-on-identity-servers)
      * [5.8.2.1   m.identity\_server](https://matrix.org/docs/spec/client_server/r0.6.1#m-identity-server)
* [6   Capabilities negotiation](https://matrix.org/docs/spec/client_server/r0.6.1#capabilities-negotiation)
  * [6.1   GET /\_matrix/client/r0/capabilities](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-capabilities)
  * [6.2   m.change\_password capability](https://matrix.org/docs/spec/client_server/r0.6.1#m-change-password-capability)
  * [6.3   m.room\_versions capability](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-versions-capability)
* [7   Pagination](https://matrix.org/docs/spec/client_server/r0.6.1#pagination)
* [8   Filtering](https://matrix.org/docs/spec/client_server/r0.6.1#filtering)
  * [8.1   Lazy-loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members)
  * [8.2   API endpoints](https://matrix.org/docs/spec/client_server/r0.6.1#api-endpoints)
    * [8.2.1   POST /\_matrix/client/r0/user/\{userId\}/filter](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-user-userid-filter)
    * [8.2.2   GET /\_matrix/client/r0/user/\{userId\}/filter/\{filterId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-user-userid-filter-filterid)
* [9   Events](https://matrix.org/docs/spec/client_server/r0.6.1#events)
  * [9.1   Types of room events](https://matrix.org/docs/spec/client_server/r0.6.1#types-of-room-events)
    * [9.1.1   Event Fields](https://matrix.org/docs/spec/client_server/r0.6.1#event-fields)
    * [9.1.2   Room Event Fields](https://matrix.org/docs/spec/client_server/r0.6.1#room-event-fields)
    * [9.1.3   State Event Fields](https://matrix.org/docs/spec/client_server/r0.6.1#state-event-fields)
  * [9.2   Size limits](https://matrix.org/docs/spec/client_server/r0.6.1#size-limits)
  * [9.3   Room Events](https://matrix.org/docs/spec/client_server/r0.6.1#room-events)
    * [9.3.1   m.room.canonical\_alias](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-canonical-alias)
    * [9.3.2   m.room.create](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-create)
    * [9.3.3   m.room.join\_rules](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-join-rules)
    * [9.3.4   m.room.member](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-member)
    * [9.3.5   m.room.power\_levels](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-power-levels)
    * [9.3.6   m.room.redaction](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-redaction)
    * [9.3.7   Historical events](https://matrix.org/docs/spec/client_server/r0.6.1#historical-events)
  * [9.4   Syncing](https://matrix.org/docs/spec/client_server/r0.6.1#syncing)
    * [9.4.1   GET /\_matrix/client/r0/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync)
    * [9.4.2   Deprecated: GET /\_matrix/client/r0/events](https://matrix.org/docs/spec/client_server/r0.6.1#deprecated-get-matrix-client-r0-events)
    * [9.4.3   Deprecated: GET /\_matrix/client/r0/initialSync](https://matrix.org/docs/spec/client_server/r0.6.1#deprecated-get-matrix-client-r0-initialsync)
    * [9.4.4   Deprecated: GET /\_matrix/client/r0/events/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#deprecated-get-matrix-client-r0-events-eventid)
  * [9.5   Getting events for a room](https://matrix.org/docs/spec/client_server/r0.6.1#getting-events-for-a-room)
    * [9.5.1   GET /\_matrix/client/r0/rooms/\{roomId\}/event/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-event-eventid)
    * [9.5.2   GET /\_matrix/client/r0/rooms/\{roomId\}/state/\{eventType\}/\{stateKey\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-state-eventtype-statekey)
    * [9.5.3   GET /\_matrix/client/r0/rooms/\{roomId\}/state](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-state)
    * [9.5.4   GET /\_matrix/client/r0/rooms/\{roomId\}/members](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-members)
    * [9.5.5   GET /\_matrix/client/r0/rooms/\{roomId\}/joined\_members](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-joined-members)
    * [9.5.6   GET /\_matrix/client/r0/rooms/\{roomId\}/messages](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-messages)
    * [9.5.7   Deprecated: GET /\_matrix/client/r0/rooms/\{roomId\}/initialSync](https://matrix.org/docs/spec/client_server/r0.6.1#deprecated-get-matrix-client-r0-rooms-roomid-initialsync)
  * [9.6   Sending events to a room](https://matrix.org/docs/spec/client_server/r0.6.1#sending-events-to-a-room)
    * [9.6.1   PUT /\_matrix/client/r0/rooms/\{roomId\}/state/\{eventType\}/\{stateKey\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-rooms-roomid-state-eventtype-statekey)
    * [9.6.2   PUT /\_matrix/client/r0/rooms/\{roomId\}/send/\{eventType\}/\{txnId\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-rooms-roomid-send-eventtype-txnid)
  * [9.7   Redactions](https://matrix.org/docs/spec/client_server/r0.6.1#redactions)
    * [9.7.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id39)
      * [9.7.1.1   m.room.redaction](https://matrix.org/docs/spec/client_server/r0.6.1#id40)
    * [9.7.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#client-behaviour)
      * [9.7.2.1   PUT /\_matrix/client/r0/rooms/\{roomId\}/redact/\{eventId\}/\{txnId\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-rooms-roomid-redact-eventid-txnid)
* [10   Rooms](https://matrix.org/docs/spec/client_server/r0.6.1#rooms)
  * [10.1   Creation](https://matrix.org/docs/spec/client_server/r0.6.1#creation)
    * [10.1.1   POST /\_matrix/client/r0/createRoom](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-createroom)
  * [10.2   Room aliases](https://matrix.org/docs/spec/client_server/r0.6.1#room-aliases)
    * [10.2.1   PUT /\_matrix/client/r0/directory/room/\{roomAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-directory-room-roomalias)
    * [10.2.2   GET /\_matrix/client/r0/directory/room/\{roomAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-directory-room-roomalias)
    * [10.2.3   DELETE /\_matrix/client/r0/directory/room/\{roomAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#delete-matrix-client-r0-directory-room-roomalias)
    * [10.2.4   GET /\_matrix/client/r0/rooms/\{roomId\}/aliases](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-aliases)
  * [10.3   Permissions](https://matrix.org/docs/spec/client_server/r0.6.1#permissions)
  * [10.4   Room membership](https://matrix.org/docs/spec/client_server/r0.6.1#room-membership)
    * [10.4.1   GET /\_matrix/client/r0/joined\_rooms](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-joined-rooms)
    * [10.4.2   Joining rooms](https://matrix.org/docs/spec/client_server/r0.6.1#joining-rooms)
      * [10.4.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/invite](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-invite)
      * [10.4.2.2   POST /\_matrix/client/r0/rooms/\{roomId\}/join](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-join)
      * [10.4.2.3   POST /\_matrix/client/r0/join/\{roomIdOrAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-join-roomidoralias)
    * [10.4.3   Leaving rooms](https://matrix.org/docs/spec/client_server/r0.6.1#leaving-rooms)
      * [10.4.3.1   POST /\_matrix/client/r0/rooms/\{roomId\}/leave](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-leave)
      * [10.4.3.2   POST /\_matrix/client/r0/rooms/\{roomId\}/forget](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-forget)
      * [10.4.3.3   POST /\_matrix/client/r0/rooms/\{roomId\}/kick](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-kick)
    * [10.4.4   Banning users in a room](https://matrix.org/docs/spec/client_server/r0.6.1#banning-users-in-a-room)
      * [10.4.4.1   POST /\_matrix/client/r0/rooms/\{roomId\}/ban](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-ban)
      * [10.4.4.2   POST /\_matrix/client/r0/rooms/\{roomId\}/unban](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-unban)
  * [10.5   Listing rooms](https://matrix.org/docs/spec/client_server/r0.6.1#listing-rooms)
    * [10.5.1   GET /\_matrix/client/r0/directory/list/room/\{roomId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-directory-list-room-roomid)
    * [10.5.2   PUT /\_matrix/client/r0/directory/list/room/\{roomId\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-directory-list-room-roomid)
    * [10.5.3   GET /\_matrix/client/r0/publicRooms](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-publicrooms)
    * [10.5.4   POST /\_matrix/client/r0/publicRooms](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-publicrooms)
* [11   User Data](https://matrix.org/docs/spec/client_server/r0.6.1#user-data)
  * [11.1   User Directory](https://matrix.org/docs/spec/client_server/r0.6.1#user-directory)
    * [11.1.1   POST /\_matrix/client/r0/user\_directory/search](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-user-directory-search)
  * [11.2   Profiles](https://matrix.org/docs/spec/client_server/r0.6.1#profiles)
    * [11.2.1   PUT /\_matrix/client/r0/profile/\{userId\}/displayname](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-profile-userid-displayname)
    * [11.2.2   GET /\_matrix/client/r0/profile/\{userId\}/displayname](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-profile-userid-displayname)
    * [11.2.3   PUT /\_matrix/client/r0/profile/\{userId\}/avatar\_url](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-profile-userid-avatar-url)
    * [11.2.4   GET /\_matrix/client/r0/profile/\{userId\}/avatar\_url](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-profile-userid-avatar-url)
    * [11.2.5   GET /\_matrix/client/r0/profile/\{userId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-profile-userid)
    * [11.2.6   Events on Change of Profile Information](https://matrix.org/docs/spec/client_server/r0.6.1#events-on-change-of-profile-information)
* [12   Security](https://matrix.org/docs/spec/client_server/r0.6.1#security)
  * [12.1   Rate limiting](https://matrix.org/docs/spec/client_server/r0.6.1#rate-limiting)
* [13   Modules](https://matrix.org/docs/spec/client_server/r0.6.1#modules)
  * [13.1   Feature Profiles](https://matrix.org/docs/spec/client_server/r0.6.1#feature-profiles)
    * [13.1.1   Summary](https://matrix.org/docs/spec/client_server/r0.6.1#summary)
    * [13.1.2   Clients](https://matrix.org/docs/spec/client_server/r0.6.1#clients)
      * [13.1.2.1   Stand-alone web \(Web\)](https://matrix.org/docs/spec/client_server/r0.6.1#stand-alone-web-web)
      * [13.1.2.2   Mobile \(Mobile\)](https://matrix.org/docs/spec/client_server/r0.6.1#mobile-mobile)
      * [13.1.2.3   Desktop \(Desktop\)](https://matrix.org/docs/spec/client_server/r0.6.1#desktop-desktop)
      * [13.1.2.4   Command Line Interface \(CLI\)](https://matrix.org/docs/spec/client_server/r0.6.1#command-line-interface-cli)
      * [13.1.2.5   Embedded \(Embedded\)](https://matrix.org/docs/spec/client_server/r0.6.1#embedded-embedded)
        * [13.1.2.5.1   Application](https://matrix.org/docs/spec/client_server/r0.6.1#application)
        * [13.1.2.5.2   Device](https://matrix.org/docs/spec/client_server/r0.6.1#device)
  * [13.2   Instant Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#id42)
    * [13.2.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id43)
      * [13.2.1.1   m.room.message](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-message)
      * [13.2.1.2   m.room.message.feedback](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-message-feedback)
      * [13.2.1.3   m.room.name](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-name)
      * [13.2.1.4   m.room.topic](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-topic)
      * [13.2.1.5   m.room.avatar](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-avatar)
      * [13.2.1.6   m.room.pinned\_events](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-pinned-events)
      * [13.2.1.7   m.room.message msgtypes](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-message-msgtypes)
        * [13.2.1.7.1   m.text](https://matrix.org/docs/spec/client_server/r0.6.1#m-text)
        * [13.2.1.7.2   m.emote](https://matrix.org/docs/spec/client_server/r0.6.1#m-emote)
        * [13.2.1.7.3   m.notice](https://matrix.org/docs/spec/client_server/r0.6.1#m-notice)
        * [13.2.1.7.4   m.image](https://matrix.org/docs/spec/client_server/r0.6.1#m-image)
        * [13.2.1.7.5   m.file](https://matrix.org/docs/spec/client_server/r0.6.1#m-file)
        * [13.2.1.7.6   m.audio](https://matrix.org/docs/spec/client_server/r0.6.1#m-audio)
        * [13.2.1.7.7   m.location](https://matrix.org/docs/spec/client_server/r0.6.1#m-location)
        * [13.2.1.7.8   m.video](https://matrix.org/docs/spec/client_server/r0.6.1#m-video)
    * [13.2.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id44)
      * [13.2.2.1   Recommendations when sending messages](https://matrix.org/docs/spec/client_server/r0.6.1#recommendations-when-sending-messages)
      * [13.2.2.2   Local echo](https://matrix.org/docs/spec/client_server/r0.6.1#local-echo)
      * [13.2.2.3   Calculating the display name for a user](https://matrix.org/docs/spec/client_server/r0.6.1#calculating-the-display-name-for-a-user)
      * [13.2.2.4   Displaying membership information with messages](https://matrix.org/docs/spec/client_server/r0.6.1#displaying-membership-information-with-messages)
      * [13.2.2.5   Calculating the display name for a room](https://matrix.org/docs/spec/client_server/r0.6.1#calculating-the-display-name-for-a-room)
      * [13.2.2.6   Forming relationships between events](https://matrix.org/docs/spec/client_server/r0.6.1#forming-relationships-between-events)
        * [13.2.2.6.1   Rich replies](https://matrix.org/docs/spec/client_server/r0.6.1#rich-replies)
          * [13.2.2.6.1.1   Fallbacks and event representation](https://matrix.org/docs/spec/client_server/r0.6.1#fallbacks-and-event-representation)
            * [13.2.2.6.1.1.1   Stripping the fallback](https://matrix.org/docs/spec/client_server/r0.6.1#stripping-the-fallback)
            * [13.2.2.6.1.1.2   Fallback for m.text, m.notice, and unrecognised message types](https://matrix.org/docs/spec/client_server/r0.6.1#fallback-for-m-text-m-notice-and-unrecognised-message-types)
            * [13.2.2.6.1.1.3   Fallback for m.emote](https://matrix.org/docs/spec/client_server/r0.6.1#fallback-for-m-emote)
            * [13.2.2.6.1.1.4   Fallback for m.image, m.video, m.audio, and m.file](https://matrix.org/docs/spec/client_server/r0.6.1#fallback-for-m-image-m-video-m-audio-and-m-file)
    * [13.2.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#server-behaviour)
    * [13.2.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#security-considerations)
  * [13.3   Voice over IP](https://matrix.org/docs/spec/client_server/r0.6.1#voice-over-ip)
    * [13.3.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id45)
      * [13.3.1.1   m.call.invite](https://matrix.org/docs/spec/client_server/r0.6.1#m-call-invite)
      * [13.3.1.2   m.call.candidates](https://matrix.org/docs/spec/client_server/r0.6.1#m-call-candidates)
      * [13.3.1.3   m.call.answer](https://matrix.org/docs/spec/client_server/r0.6.1#m-call-answer)
      * [13.3.1.4   m.call.hangup](https://matrix.org/docs/spec/client_server/r0.6.1#m-call-hangup)
    * [13.3.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id46)
      * [13.3.2.1   Glare](https://matrix.org/docs/spec/client_server/r0.6.1#glare)
    * [13.3.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id47)
      * [13.3.3.1   GET /\_matrix/client/r0/voip/turnServer](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-voip-turnserver)
    * [13.3.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id48)
  * [13.4   Typing Notifications](https://matrix.org/docs/spec/client_server/r0.6.1#id49)
    * [13.4.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id50)
      * [13.4.1.1   m.typing](https://matrix.org/docs/spec/client_server/r0.6.1#m-typing)
    * [13.4.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id51)
      * [13.4.2.1   PUT /\_matrix/client/r0/rooms/\{roomId\}/typing/\{userId\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-rooms-roomid-typing-userid)
    * [13.4.3   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id52)
  * [13.5   Receipts](https://matrix.org/docs/spec/client_server/r0.6.1#id53)
    * [13.5.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id54)
      * [13.5.1.1   m.receipt](https://matrix.org/docs/spec/client_server/r0.6.1#m-receipt)
    * [13.5.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id55)
      * [13.5.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/receipt/\{receiptType\}/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-receipt-receipttype-eventid)
    * [13.5.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id56)
    * [13.5.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id57)
  * [13.6   Fully read markers](https://matrix.org/docs/spec/client_server/r0.6.1#id58)
    * [13.6.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id59)
      * [13.6.1.1   m.fully\_read](https://matrix.org/docs/spec/client_server/r0.6.1#m-fully-read)
    * [13.6.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id60)
      * [13.6.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/read\_markers](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-read-markers)
    * [13.6.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id61)
  * [13.7   Presence](https://matrix.org/docs/spec/client_server/r0.6.1#id62)
    * [13.7.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id63)
      * [13.7.1.1   m.presence](https://matrix.org/docs/spec/client_server/r0.6.1#m-presence)
    * [13.7.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id64)
      * [13.7.2.1   PUT /\_matrix/client/r0/presence/\{userId\}/status](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-presence-userid-status)
      * [13.7.2.2   GET /\_matrix/client/r0/presence/\{userId\}/status](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-presence-userid-status)
      * [13.7.2.3   Last active ago](https://matrix.org/docs/spec/client_server/r0.6.1#last-active-ago)
      * [13.7.2.4   Idle timeout](https://matrix.org/docs/spec/client_server/r0.6.1#idle-timeout)
    * [13.7.3   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id65)
  * [13.8   Content repository](https://matrix.org/docs/spec/client_server/r0.6.1#id66)
    * [13.8.1   Matrix Content \(MXC\) URIs](https://matrix.org/docs/spec/client_server/r0.6.1#matrix-content-mxc-uris)
    * [13.8.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id67)
      * [13.8.2.1   POST /\_matrix/media/r0/upload](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-media-r0-upload)
      * [13.8.2.2   GET /\_matrix/media/r0/download/\{serverName\}/\{mediaId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-media-r0-download-servername-mediaid)
      * [13.8.2.3   GET /\_matrix/media/r0/download/\{serverName\}/\{mediaId\}/\{fileName\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-media-r0-download-servername-mediaid-filename)
      * [13.8.2.4   GET /\_matrix/media/r0/thumbnail/\{serverName\}/\{mediaId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-media-r0-thumbnail-servername-mediaid)
      * [13.8.2.5   GET /\_matrix/media/r0/preview\_url](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-media-r0-preview-url)
      * [13.8.2.6   GET /\_matrix/media/r0/config](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-media-r0-config)
      * [13.8.2.7   Thumbnails](https://matrix.org/docs/spec/client_server/r0.6.1#thumbnails)
    * [13.8.3   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id69)
  * [13.9   Send-to-Device messaging](https://matrix.org/docs/spec/client_server/r0.6.1#id70)
    * [13.9.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id71)
    * [13.9.2   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id72)
    * [13.9.3   Protocol definitions](https://matrix.org/docs/spec/client_server/r0.6.1#protocol-definitions)
      * [13.9.3.1   PUT /\_matrix/client/r0/sendToDevice/\{eventType\}/\{txnId\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-sendtodevice-eventtype-txnid)
      * [13.9.3.2   Extensions to /sync](https://matrix.org/docs/spec/client_server/r0.6.1#extensions-to-sync)
  * [13.10   Device Management](https://matrix.org/docs/spec/client_server/r0.6.1#id73)
    * [13.10.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id74)
      * [13.10.1.1   GET /\_matrix/client/r0/devices](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-devices)
      * [13.10.1.2   GET /\_matrix/client/r0/devices/\{deviceId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-devices-deviceid)
      * [13.10.1.3   PUT /\_matrix/client/r0/devices/\{deviceId\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-devices-deviceid)
      * [13.10.1.4   DELETE /\_matrix/client/r0/devices/\{deviceId\}](https://matrix.org/docs/spec/client_server/r0.6.1#delete-matrix-client-r0-devices-deviceid)
      * [13.10.1.5   POST /\_matrix/client/r0/delete\_devices](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-delete-devices)
    * [13.10.2   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id75)
  * [13.11   End-to-End Encryption](https://matrix.org/docs/spec/client_server/r0.6.1#id76)
    * [13.11.1   Key Distribution](https://matrix.org/docs/spec/client_server/r0.6.1#key-distribution)
      * [13.11.1.1   Overview](https://matrix.org/docs/spec/client_server/r0.6.1#id77)
      * [13.11.1.2   Key algorithms](https://matrix.org/docs/spec/client_server/r0.6.1#key-algorithms)
      * [13.11.1.3   Device keys](https://matrix.org/docs/spec/client_server/r0.6.1#id78)
      * [13.11.1.4   Uploading keys](https://matrix.org/docs/spec/client_server/r0.6.1#uploading-keys)
      * [13.11.1.5   Tracking the device list for a user](https://matrix.org/docs/spec/client_server/r0.6.1#tracking-the-device-list-for-a-user)
      * [13.11.1.6   Sending encrypted attachments](https://matrix.org/docs/spec/client_server/r0.6.1#sending-encrypted-attachments)
        * [13.11.1.6.1   Extensions to m.message msgtypes](https://matrix.org/docs/spec/client_server/r0.6.1#extensions-to-m-message-msgtypes)
      * [13.11.1.7   Claiming one-time keys](https://matrix.org/docs/spec/client_server/r0.6.1#claiming-one-time-keys)
    * [13.11.2   Device verification](https://matrix.org/docs/spec/client_server/r0.6.1#device-verification)
      * [13.11.2.1   Key verification framework](https://matrix.org/docs/spec/client_server/r0.6.1#key-verification-framework)
        * [13.11.2.1.1   m.key.verification.request](https://matrix.org/docs/spec/client_server/r0.6.1#m-key-verification-request)
        * [13.11.2.1.2   m.key.verification.start](https://matrix.org/docs/spec/client_server/r0.6.1#m-key-verification-start)
        * [13.11.2.1.3   m.key.verification.cancel](https://matrix.org/docs/spec/client_server/r0.6.1#m-key-verification-cancel)
      * [13.11.2.2   Short Authentication String \(SAS\) verification](https://matrix.org/docs/spec/client_server/r0.6.1#short-authentication-string-sas-verification)
        * [13.11.2.2.1   Error and exception handling](https://matrix.org/docs/spec/client_server/r0.6.1#error-and-exception-handling)
        * [13.11.2.2.2   Verification messages specific to SAS](https://matrix.org/docs/spec/client_server/r0.6.1#verification-messages-specific-to-sas)
        * [13.11.2.2.3   m.key.verification.start \(m.sas.v1\)](https://matrix.org/docs/spec/client_server/r0.6.1#m-key-verification-start-m-sas-v1)
        * [13.11.2.2.4   m.key.verification.accept](https://matrix.org/docs/spec/client_server/r0.6.1#m-key-verification-accept)
        * [13.11.2.2.5   m.key.verification.key](https://matrix.org/docs/spec/client_server/r0.6.1#m-key-verification-key)
        * [13.11.2.2.6   m.key.verification.mac](https://matrix.org/docs/spec/client_server/r0.6.1#m-key-verification-mac)
        * [13.11.2.2.7   HKDF calculation](https://matrix.org/docs/spec/client_server/r0.6.1#hkdf-calculation)
        * [13.11.2.2.8   SAS method: decimal](https://matrix.org/docs/spec/client_server/r0.6.1#sas-method-decimal)
        * [13.11.2.2.9   SAS method: emoji](https://matrix.org/docs/spec/client_server/r0.6.1#sas-method-emoji)
    * [13.11.3   Sharing keys between devices](https://matrix.org/docs/spec/client_server/r0.6.1#sharing-keys-between-devices)
      * [13.11.3.1   Key requests](https://matrix.org/docs/spec/client_server/r0.6.1#key-requests)
      * [13.11.3.2   Key exports](https://matrix.org/docs/spec/client_server/r0.6.1#key-exports)
        * [13.11.3.2.1   Key export format](https://matrix.org/docs/spec/client_server/r0.6.1#key-export-format)
    * [13.11.4   Messaging Algorithms](https://matrix.org/docs/spec/client_server/r0.6.1#messaging-algorithms)
      * [13.11.4.1   Messaging Algorithm Names](https://matrix.org/docs/spec/client_server/r0.6.1#messaging-algorithm-names)
      * [13.11.4.2   m.olm.v1.curve25519-aes-sha2](https://matrix.org/docs/spec/client_server/r0.6.1#m-olm-v1-curve25519-aes-sha2)
        * [13.11.4.2.1   Recovering from undecryptable messages](https://matrix.org/docs/spec/client_server/r0.6.1#recovering-from-undecryptable-messages)
      * [13.11.4.3   m.megolm.v1.aes-sha2](https://matrix.org/docs/spec/client_server/r0.6.1#m-megolm-v1-aes-sha2)
    * [13.11.5   Protocol definitions](https://matrix.org/docs/spec/client_server/r0.6.1#id80)
      * [13.11.5.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id81)
        * [13.11.5.1.1   m.room.encryption](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-encryption)
        * [13.11.5.1.2   m.room.encrypted](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-encrypted)
        * [13.11.5.1.3   m.room\_key](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-key)
        * [13.11.5.1.4   m.room\_key\_request](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-key-request)
        * [13.11.5.1.5   m.forwarded\_room\_key](https://matrix.org/docs/spec/client_server/r0.6.1#m-forwarded-room-key)
        * [13.11.5.1.6   m.dummy](https://matrix.org/docs/spec/client_server/r0.6.1#id82)
      * [13.11.5.2   Key management API](https://matrix.org/docs/spec/client_server/r0.6.1#key-management-api)
        * [13.11.5.2.1   POST /\_matrix/client/r0/keys/upload](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-keys-upload)
        * [13.11.5.2.2   POST /\_matrix/client/r0/keys/query](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-keys-query)
        * [13.11.5.2.3   POST /\_matrix/client/r0/keys/claim](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-keys-claim)
        * [13.11.5.2.4   GET /\_matrix/client/r0/keys/changes](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-keys-changes)
      * [13.11.5.3   Extensions to /sync](https://matrix.org/docs/spec/client_server/r0.6.1#id84)
  * [13.12   Room History Visibility](https://matrix.org/docs/spec/client_server/r0.6.1#room-history-visibility)
    * [13.12.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id85)
      * [13.12.1.1   m.room.history\_visibility](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-history-visibility)
    * [13.12.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id86)
    * [13.12.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id87)
    * [13.12.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id88)
  * [13.13   Push Notifications](https://matrix.org/docs/spec/client_server/r0.6.1#id89)
    * [13.13.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id90)
      * [13.13.1.1   GET /\_matrix/client/r0/pushers](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-pushers)
      * [13.13.1.2   POST /\_matrix/client/r0/pushers/set](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-pushers-set)
      * [13.13.1.3   Listing Notifications](https://matrix.org/docs/spec/client_server/r0.6.1#listing-notifications)
        * [13.13.1.3.1   GET /\_matrix/client/r0/notifications](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-notifications)
      * [13.13.1.4   Receiving notifications](https://matrix.org/docs/spec/client_server/r0.6.1#id91)
      * [13.13.1.5   Push Rules](https://matrix.org/docs/spec/client_server/r0.6.1#push-rules)
        * [13.13.1.5.1   Actions](https://matrix.org/docs/spec/client_server/r0.6.1#actions)
          * [13.13.1.5.1.1   Tweaks](https://matrix.org/docs/spec/client_server/r0.6.1#tweaks)
        * [13.13.1.5.2   Predefined Rules](https://matrix.org/docs/spec/client_server/r0.6.1#predefined-rules)
          * [13.13.1.5.2.1   Default Override Rules](https://matrix.org/docs/spec/client_server/r0.6.1#default-override-rules)
            * [13.13.1.5.2.1.1   .m.rule.master](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-master)
            * [13.13.1.5.2.1.2   .m.rule.suppress\_notices](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-suppress-notices)
            * [13.13.1.5.2.1.3   .m.rule.invite\_for\_me](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-invite-for-me)
            * [13.13.1.5.2.1.4   .m.rule.member\_event](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-member-event)
            * [13.13.1.5.2.1.5   .m.rule.contains\_display\_name](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-contains-display-name)
            * [13.13.1.5.2.1.6   .m.rule.tombstone](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-tombstone)
            * [13.13.1.5.2.1.7   .m.rule.roomnotif](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-roomnotif)
          * [13.13.1.5.2.2   Default Content Rules](https://matrix.org/docs/spec/client_server/r0.6.1#default-content-rules)
            * [13.13.1.5.2.2.1   .m.rule.contains\_user\_name](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-contains-user-name)
          * [13.13.1.5.2.3   Default Underride Rules](https://matrix.org/docs/spec/client_server/r0.6.1#default-underride-rules)
            * [13.13.1.5.2.3.1   .m.rule.call](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-call)
            * [13.13.1.5.2.3.2   .m.rule.encrypted\_room\_one\_to\_one](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-encrypted-room-one-to-one)
            * [13.13.1.5.2.3.3   .m.rule.room\_one\_to\_one](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-room-one-to-one)
            * [13.13.1.5.2.3.4   .m.rule.message](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-message)
            * [13.13.1.5.2.3.5   .m.rule.encrypted](https://matrix.org/docs/spec/client_server/r0.6.1#m-rule-encrypted)
        * [13.13.1.5.3   Conditions](https://matrix.org/docs/spec/client_server/r0.6.1#conditions)
      * [13.13.1.6   Push Rules: API](https://matrix.org/docs/spec/client_server/r0.6.1#push-rules-api)
        * [13.13.1.6.1   GET /\_matrix/client/r0/pushrules/](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-pushrules)
        * [13.13.1.6.2   GET /\_matrix/client/r0/pushrules/\{scope\}/\{kind\}/\{ruleId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-pushrules-scope-kind-ruleid)
        * [13.13.1.6.3   DELETE /\_matrix/client/r0/pushrules/\{scope\}/\{kind\}/\{ruleId\}](https://matrix.org/docs/spec/client_server/r0.6.1#delete-matrix-client-r0-pushrules-scope-kind-ruleid)
        * [13.13.1.6.4   PUT /\_matrix/client/r0/pushrules/\{scope\}/\{kind\}/\{ruleId\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-pushrules-scope-kind-ruleid)
        * [13.13.1.6.5   GET /\_matrix/client/r0/pushrules/\{scope\}/\{kind\}/\{ruleId\}/enabled](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-pushrules-scope-kind-ruleid-enabled)
        * [13.13.1.6.6   PUT /\_matrix/client/r0/pushrules/\{scope\}/\{kind\}/\{ruleId\}/enabled](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-pushrules-scope-kind-ruleid-enabled)
        * [13.13.1.6.7   GET /\_matrix/client/r0/pushrules/\{scope\}/\{kind\}/\{ruleId\}/actions](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-pushrules-scope-kind-ruleid-actions)
        * [13.13.1.6.8   PUT /\_matrix/client/r0/pushrules/\{scope\}/\{kind\}/\{ruleId\}/actions](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-pushrules-scope-kind-ruleid-actions)
      * [13.13.1.7   Push Rules: Events](https://matrix.org/docs/spec/client_server/r0.6.1#push-rules-events)
        * [13.13.1.7.1   m.push\_rules](https://matrix.org/docs/spec/client_server/r0.6.1#m-push-rules)
        * [13.13.1.7.2   Examples](https://matrix.org/docs/spec/client_server/r0.6.1#examples)
    * [13.13.2   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id96)
    * [13.13.3   Push Gateway behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#push-gateway-behaviour)
      * [13.13.3.1   Recommendations for APNS](https://matrix.org/docs/spec/client_server/r0.6.1#recommendations-for-apns)
    * [13.13.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id97)
  * [13.14   Third party invites](https://matrix.org/docs/spec/client_server/r0.6.1#third-party-invites)
    * [13.14.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id99)
      * [13.14.1.1   m.room.third\_party\_invite](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-third-party-invite)
    * [13.14.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id100)
      * [13.14.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/invite](https://matrix.org/docs/spec/client_server/r0.6.1#id101)
    * [13.14.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id102)
    * [13.14.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id103)
  * [13.15   Server Side Search](https://matrix.org/docs/spec/client_server/r0.6.1#id104)
    * [13.15.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id105)
      * [13.15.1.1   POST /\_matrix/client/r0/search](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-search)
    * [13.15.2   Search Categories](https://matrix.org/docs/spec/client_server/r0.6.1#search-categories)
      * [13.15.2.1   room\_events](https://matrix.org/docs/spec/client_server/r0.6.1#id108)
    * [13.15.3   Ordering](https://matrix.org/docs/spec/client_server/r0.6.1#ordering)
    * [13.15.4   Groups](https://matrix.org/docs/spec/client_server/r0.6.1#groups)
    * [13.15.5   Pagination](https://matrix.org/docs/spec/client_server/r0.6.1#id109)
    * [13.15.6   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id110)
  * [13.16   Guest Access](https://matrix.org/docs/spec/client_server/r0.6.1#guest-access)
    * [13.16.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id111)
      * [13.16.1.1   m.room.guest\_access](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-guest-access)
    * [13.16.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id112)
    * [13.16.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id114)
    * [13.16.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id115)
  * [13.17   Room Previews](https://matrix.org/docs/spec/client_server/r0.6.1#id116)
    * [13.17.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id117)
      * [13.17.1.1   GET /\_matrix/client/r0/events](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-events)
    * [13.17.2   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id121)
    * [13.17.3   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id122)
  * [13.18   Room Tagging](https://matrix.org/docs/spec/client_server/r0.6.1#room-tagging)
    * [13.18.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id123)
      * [13.18.1.1   m.tag](https://matrix.org/docs/spec/client_server/r0.6.1#m-tag)
    * [13.18.2   Client Behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id124)
      * [13.18.2.1   GET /\_matrix/client/r0/user/\{userId\}/rooms/\{roomId\}/tags](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-user-userid-rooms-roomid-tags)
      * [13.18.2.2   PUT /\_matrix/client/r0/user/\{userId\}/rooms/\{roomId\}/tags/\{tag\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-user-userid-rooms-roomid-tags-tag)
      * [13.18.2.3   DELETE /\_matrix/client/r0/user/\{userId\}/rooms/\{roomId\}/tags/\{tag\}](https://matrix.org/docs/spec/client_server/r0.6.1#delete-matrix-client-r0-user-userid-rooms-roomid-tags-tag)
  * [13.19   Client Config](https://matrix.org/docs/spec/client_server/r0.6.1#id125)
    * [13.19.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id126)
    * [13.19.2   Client Behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id127)
      * [13.19.2.1   PUT /\_matrix/client/r0/user/\{userId\}/account\_data/\{type\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-user-userid-account-data-type)
      * [13.19.2.2   GET /\_matrix/client/r0/user/\{userId\}/account\_data/\{type\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-user-userid-account-data-type)
      * [13.19.2.3   PUT /\_matrix/client/r0/user/\{userId\}/rooms/\{roomId\}/account\_data/\{type\}](https://matrix.org/docs/spec/client_server/r0.6.1#put-matrix-client-r0-user-userid-rooms-roomid-account-data-type)
      * [13.19.2.4   GET /\_matrix/client/r0/user/\{userId\}/rooms/\{roomId\}/account\_data/\{type\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-user-userid-rooms-roomid-account-data-type)
    * [13.19.3   Server Behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id128)
  * [13.20   Server Administration](https://matrix.org/docs/spec/client_server/r0.6.1#id129)
    * [13.20.1   Client Behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id130)
      * [13.20.1.1   GET /\_matrix/client/r0/admin/whois/\{userId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-admin-whois-userid)
  * [13.21   Event Context](https://matrix.org/docs/spec/client_server/r0.6.1#id131)
    * [13.21.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id132)
      * [13.21.1.1   GET /\_matrix/client/r0/rooms/\{roomId\}/context/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-context-eventid)
    * [13.21.2   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id135)
  * [13.22   SSO client login](https://matrix.org/docs/spec/client_server/r0.6.1#sso-client-login)
    * [13.22.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id136)
      * [13.22.1.1   GET /\_matrix/client/r0/login/sso/redirect](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-login-sso-redirect)
    * [13.22.2   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id137)
      * [13.22.2.1   Handling the redirect endpoint](https://matrix.org/docs/spec/client_server/r0.6.1#handling-the-redirect-endpoint)
      * [13.22.2.2   Handling the authentication endpoint](https://matrix.org/docs/spec/client_server/r0.6.1#handling-the-authentication-endpoint)
  * [13.23   Direct Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#id140)
    * [13.23.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id141)
      * [13.23.1.1   m.direct](https://matrix.org/docs/spec/client_server/r0.6.1#m-direct)
    * [13.23.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id142)
    * [13.23.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id143)
  * [13.24   Ignoring Users](https://matrix.org/docs/spec/client_server/r0.6.1#id144)
    * [13.24.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id145)
      * [13.24.1.1   m.ignored\_user\_list](https://matrix.org/docs/spec/client_server/r0.6.1#m-ignored-user-list)
    * [13.24.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id146)
    * [13.24.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id147)
  * [13.25   Sticker Messages](https://matrix.org/docs/spec/client_server/r0.6.1#sticker-messages)
    * [13.25.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id148)
      * [13.25.1.1   m.sticker](https://matrix.org/docs/spec/client_server/r0.6.1#m-sticker)
    * [13.25.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id149)
  * [13.26   Reporting Content](https://matrix.org/docs/spec/client_server/r0.6.1#id150)
    * [13.26.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id151)
      * [13.26.1.1   POST /\_matrix/client/r0/rooms/\{roomId\}/report/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-report-eventid)
    * [13.26.2   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id152)
  * [13.27   Third Party Networks](https://matrix.org/docs/spec/client_server/r0.6.1#id153)
    * [13.27.1   Third Party Lookups](https://matrix.org/docs/spec/client_server/r0.6.1#third-party-lookups)
      * [13.27.1.1   GET /\_matrix/client/r0/thirdparty/protocols](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-thirdparty-protocols)
      * [13.27.1.2   GET /\_matrix/client/r0/thirdparty/protocol/\{protocol\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-thirdparty-protocol-protocol)
      * [13.27.1.3   GET /\_matrix/client/r0/thirdparty/location/\{protocol\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-thirdparty-location-protocol)
      * [13.27.1.4   GET /\_matrix/client/r0/thirdparty/user/\{protocol\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-thirdparty-user-protocol)
      * [13.27.1.5   GET /\_matrix/client/r0/thirdparty/location](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-thirdparty-location)
      * [13.27.1.6   GET /\_matrix/client/r0/thirdparty/user](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-thirdparty-user)
  * [13.28   OpenID](https://matrix.org/docs/spec/client_server/r0.6.1#id154)
    * [13.28.1   POST /\_matrix/client/r0/user/\{userId\}/openid/request\_token](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-user-userid-openid-request-token)
  * [13.29   Server Access Control Lists \(ACLs\) for rooms](https://matrix.org/docs/spec/client_server/r0.6.1#server-access-control-lists-acls-for-rooms)
    * [13.29.1   m.room.server\_acl](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-server-acl)
    * [13.29.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id155)
    * [13.29.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id156)
    * [13.29.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id157)
  * [13.30   User, room, and group mentions](https://matrix.org/docs/spec/client_server/r0.6.1#user-room-and-group-mentions)
    * [13.30.1   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id158)
  * [13.31   Room Upgrades](https://matrix.org/docs/spec/client_server/r0.6.1#id160)
    * [13.31.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id161)
      * [13.31.1.1   m.room.tombstone](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-tombstone)
    * [13.31.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id162)
      * [13.31.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/upgrade](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-upgrade)
    * [13.31.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id163)
  * [13.32   Server Notices](https://matrix.org/docs/spec/client_server/r0.6.1#id164)
    * [13.32.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id165)
      * [13.32.1.1   m.room.message \(m.server\_notice\)](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-message-m-server-notice)
    * [13.32.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id166)
    * [13.32.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id167)
  * [13.33   Moderation policy lists](https://matrix.org/docs/spec/client_server/r0.6.1#moderation-policy-lists)
    * [13.33.1   m.ban recommendation](https://matrix.org/docs/spec/client_server/r0.6.1#m-ban-recommendation)
    * [13.33.2   Subscribing to policy lists](https://matrix.org/docs/spec/client_server/r0.6.1#subscribing-to-policy-lists)
    * [13.33.3   Sharing](https://matrix.org/docs/spec/client_server/r0.6.1#sharing)
    * [13.33.4   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id168)
      * [13.33.4.1   m.policy.rule.user](https://matrix.org/docs/spec/client_server/r0.6.1#m-policy-rule-user)
      * [13.33.4.2   m.policy.rule.room](https://matrix.org/docs/spec/client_server/r0.6.1#m-policy-rule-room)
      * [13.33.4.3   m.policy.rule.server](https://matrix.org/docs/spec/client_server/r0.6.1#m-policy-rule-server)
    * [13.33.5   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id169)
    * [13.33.6   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id170)
    * [13.33.7   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id171)

# [1   Changelog](https://matrix.org/docs/spec/client_server/r0.6.1#id172)

Version: r0.6.1

New Endpoints

* Added /rooms/\{roomId\}/aliases for retrieving local aliases for a room. \([#2562](https://github.com/matrix-org/matrix-doc/issues/2562)\)

Backwards Compatible Changes

* Added data structures for defining moderation policies in rooms per [MSC2313](https://github.com/matrix-org/matrix-doc/pull/2313). \([#2434](https://github.com/matrix-org/matrix-doc/issues/2434)\)
* Optionally invalidate other access tokens during password modification per [MSC2457](https://github.com/matrix-org/matrix-doc/pull/2457). \([#2523](https://github.com/matrix-org/matrix-doc/issues/2523)\)
* Add User-Interactive Authentication for SSO-backed homeserver per [MSC2454](https://github.com/matrix-org/matrix-doc/pull/2454). \([#2532](https://github.com/matrix-org/matrix-doc/issues/2532)\)
* Add soft-logout support per [MSC1466](https://github.com/matrix-org/matrix-doc/issues/1466). \([#2546](https://github.com/matrix-org/matrix-doc/issues/2546)\)
* Replaced legacy room alias handling with a more sustainable solution per [MSC2432](https://github.com/matrix-org/matrix-doc/pull/2432). \([#2562](https://github.com/matrix-org/matrix-doc/issues/2562)\)

Spec Clarifications

* List available enum values for the room versions capability. \([#2245](https://github.com/matrix-org/matrix-doc/issues/2245)\)
* Fix various spelling errors throughout the specification. \([#2351](https://github.com/matrix-org/matrix-doc/issues/2351), [#2415](https://github.com/matrix-org/matrix-doc/issues/2415), [#2453](https://github.com/matrix-org/matrix-doc/issues/2453), [#2524](https://github.com/matrix-org/matrix-doc/issues/2524), [#2553](https://github.com/matrix-org/matrix-doc/issues/2553), [#2569](https://github.com/matrix-org/matrix-doc/issues/2569)\)
* Minor clarifications to token-based User-Interactive Authentication. \([#2369](https://github.com/matrix-org/matrix-doc/issues/2369)\)
* Minor clarification for what the user directory searches. \([#2381](https://github.com/matrix-org/matrix-doc/issues/2381)\)
* Fix key export format example to match the specification. \([#2430](https://github.com/matrix-org/matrix-doc/issues/2430)\)
* Clarify the IV data type for encrypted files. \([#2492](https://github.com/matrix-org/matrix-doc/issues/2492)\)
* Fix the .m.rule.contains\_user\_name default push rule to set the highlight tweak. \([#2519](https://github.com/matrix-org/matrix-doc/issues/2519)\)
* Clarify that an event\_id is returned when sending events. \([#2525](https://github.com/matrix-org/matrix-doc/issues/2525)\)

This version of the specification is generated from [matrix-doc](https://github.com/matrix-org/matrix-doc) as of Git commit [master,07d460635](https://github.com/matrix-org/matrix-doc/tree/07d460635).

For the full historical changelog, see <https://github.com/matrix-org/matrix-doc/blob/master/changelogs/client_server.rst>

## [1.1   Other versions of this specification](https://matrix.org/docs/spec/client_server/r0.6.1#id173)

The following other versions are also available, in reverse chronological order:

* [HEAD](https://matrix.org/docs/spec/client_server/unstable.html): Includes all changes since the latest versioned release.
* [r0.6.1](https://matrix.org/docs/spec/client_server/r0.6.1.html)
* [r0.6.0](https://matrix.org/docs/spec/client_server/r0.6.0.html)
* [r0.5.0](https://matrix.org/docs/spec/client_server/r0.5.0.html)
* [r0.4.0](https://matrix.org/docs/spec/client_server/r0.4.0.html)
* [r0.3.0](https://matrix.org/docs/spec/client_server/r0.3.0.html)
* [r0.2.0](https://matrix.org/docs/spec/client_server/r0.2.0.html)
* [r0.1.0](https://matrix.org/docs/spec/client_server/r0.1.0.html)
* [r0.0.1](https://matrix.org/docs/spec/r0.0.1/client_server.html)
* [r0.0.0](https://matrix.org/docs/spec/r0.0.0/client_server.html)
* [Legacy](https://matrix.org/docs/spec/legacy/#client-server-api): The last draft before the spec was formally released in version r0.0.0.

# [2   API Standards](https://matrix.org/docs/spec/client_server/r0.6.1#id174)

<!-- TODO: Move a lot of this to a common area for all specs. --><!-- TODO
Need to specify any HMAC or access_token lifetime/ratcheting tricks
We need to specify capability negotiation for extensible transports -->

The mandatory baseline for client-server communication in Matrix is exchanging JSON objects over HTTP APIs. HTTPS is recommended for communication, although HTTP may be supported as a fallback to support basic HTTP clients. More efficient optional transports will in future be supported as optional extensions \- e.g. a packed binary encoding over stream-cipher encrypted TCP socket for low-bandwidth/low-roundtrip mobile usage. For the default HTTP transport, all API calls use a Content-Type of application/json. In addition, all strings MUST be encoded as UTF-8. Clients are authenticated using opaque access\_token strings \(see [Client Authentication](https://matrix.org/docs/spec/client_server/r0.6.1#client-authentication) for details\), passed as a query string parameter on all requests.

The names of the API endpoints for the HTTP transport follow a convention of using underscores to separate words \(for example /delete\_devices\). The key names in JSON objects passed over the API also follow this convention.

Note

There are a few historical exceptions to this rule, such as /createRoom. A future version of this specification will address the inconsistency.

Any errors which occur at the Matrix API level MUST return a "standard error response". This is a JSON object which looks like:

\{
  "errcode": "\<error code>",
  "error": "\<error message>"
\}

The error string will be a human-readable error message, usually a sentence explaining what went wrong. The errcode string will be a unique string which can be used to handle an error message e.g. M\_FORBIDDEN. These error codes should have their namespace first in ALL CAPS, followed by a single \_ to ease separating the namespace from the error code. For example, if there was a custom namespace com.mydomain.here, and a FORBIDDEN code, the error code should look like COM.MYDOMAIN.HERE\_FORBIDDEN. There may be additional keys depending on the error, but the keys error and errcode MUST always be present.

Errors are generally best expressed by their error code rather than the HTTP status code returned. When encountering the error code M\_UNKNOWN, clients should prefer the HTTP status code as a more reliable reference for what the issue was. For example, if the client receives an error code of M\_NOT\_FOUND but the request gave a 400 Bad Request status code, the client should treat the error as if the resource was not found. However, if the client were to receive an error code of M\_UNKNOWN with a 400 Bad Request, the client should assume that the request being made was invalid.

The common error codes are:

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name"><tt class="docutils literal">M_FORBIDDEN</tt>:</th><td class="field-body"><p class="first">Forbidden access, e.g. joining a room without permission, failed login.</p></td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_UNKNOWN_TOKEN</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body"><p class="first">The access token specified was not recognised.</p><p>An additional response parameter, <tt class="docutils literal">soft_logout</tt>, might be present on the response for 401 HTTP status codes. See <a class="reference external" href="https://matrix.org/docs/spec/client_server/r0.6.1#soft-logout">the soft logout section</a> for more information.</p></td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_MISSING_TOKEN</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body"><p class="first">No access token was specified for the request.</p></td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_BAD_JSON</tt>:</th><td class="field-body"><p class="first">Request contained valid JSON, but it was malformed in some way, e.g. missing required keys, invalid values for keys.</p></td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_NOT_JSON</tt>:</th><td class="field-body"><p class="first">Request did not contain valid JSON.</p></td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_NOT_FOUND</tt>:</th><td class="field-body"><p class="first">No resource was found for this request.</p></td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_LIMIT_EXCEEDED</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body"><p class="first">Too many requests have been sent in a short period of time. Wait a while then try again.</p></td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_UNKNOWN</tt>:</th><td class="field-body"><p class="first last">An unknown error has occurred.</p></td></tr></tbody></table>

Other error codes the client might encounter are:

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name"><tt class="docutils literal">M_UNRECOGNIZED</tt>:</th><td class="field-body">The server did not understand the request.</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_UNAUTHORIZED</tt>:</th><td class="field-body">The request was not correctly authorized. Usually due to login failures.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_USER_DEACTIVATED</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The user ID associated with the request has been deactivated. Typically for endpoints that prove authentication, such as <tt class="docutils literal">/login</tt>.</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_USER_IN_USE</tt>:</th><td class="field-body">Encountered when trying to register a user ID which has been taken.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_INVALID_USERNAME</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">Encountered when trying to register a user ID which is not valid.</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_ROOM_IN_USE</tt>:</th><td class="field-body">Sent when the room alias given to the <tt class="docutils literal">createRoom</tt> API is already in use.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_INVALID_ROOM_STATE</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">Sent when the initial state given to the <tt class="docutils literal">createRoom</tt> API is invalid.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_THREEPID_IN_USE</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">Sent when a threepid given to an API cannot be used because the same threepid is already in use.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_THREEPID_NOT_FOUND</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">Sent when a threepid given to an API cannot be used because no record matching the threepid was found.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_THREEPID_AUTH_FAILED</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">Authentication could not be performed on the third party identifier.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_THREEPID_DENIED</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The server does not permit this third party identifier. This may happen if the server only permits, for example, email addresses from a particular domain.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_SERVER_NOT_TRUSTED</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The client's request used a third party server, eg. identity server, that this server does not trust.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_UNSUPPORTED_ROOM_VERSION</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The client's request to create a room used a room version that the server does not support.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_INCOMPATIBLE_ROOM_VERSION</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The client attempted to join a room that has a version the server does not support. Inspect the <tt class="docutils literal">room_version</tt> property of the error response for the room's version.</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_BAD_STATE</tt>:</th><td class="field-body">The state change requested cannot be performed, such as attempting to unban a user who is not banned.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_GUEST_ACCESS_FORBIDDEN</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The room or resource does not permit guests to access it.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_CAPTCHA_NEEDED</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">A Captcha is required to complete the request.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_CAPTCHA_INVALID</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The Captcha provided did not match what was expected.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_MISSING_PARAM</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">A required parameter was missing from the request.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_INVALID_PARAM</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">A parameter that was specified has the wrong value. For example, the server expected an integer and instead received a string.</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_TOO_LARGE</tt>:</th><td class="field-body">The request or entity was too large.</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">M_EXCLUSIVE</tt>:</th><td class="field-body">The resource being requested is reserved by an application service, or the application service making the request has not created the resource.</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_RESOURCE_LIMIT_EXCEEDED</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The request cannot be completed because the homeserver has reached a resource limit imposed on it. For example, a homeserver held in a shared hosting environment may reach a resource limit if it starts using too much memory or disk space. The error MUST have an <tt class="docutils literal">admin_contact</tt> field to provide the user receiving the error a place to reach out to. Typically, this error will appear on routes which attempt to modify state (eg: sending messages, account data, etc) and not routes which only read state (eg: <tt class="docutils literal">/sync</tt>, get account data, etc).</td></tr><tr class="field"><th class="field-name" colspan="2"><tt class="docutils literal">M_CANNOT_LEAVE_SERVER_NOTICE_ROOM</tt>:</th></tr><tr class="field"><td>&nbsp;</td><td class="field-body">The user is unable to reject an invite to join the server notices room. See the <a class="reference external" href="https://matrix.org/docs/spec/client_server/r0.6.1#server-notices">Server Notices</a> module for more information.</td></tr></tbody></table>
<!-- TODO: More error codes (covered by other issues) --><!-- * M_CONSENT_NOT_GIVEN                - GDPR: https://github.com/matrix-org/matrix-doc/issues/1512 -->

The client-server API typically uses HTTP PUT to submit requests with a client-generated transaction identifier. This means that these requests are idempotent. The scope of a transaction identifier is a particular access token. It **only** serves to identify new requests from retransmits. After the request has finished, the \{txnId\} value should be changed \(how is not specified; a monotonically increasing integer is recommended\).

Some API endpoints may allow or require the use of POST requests without a transaction ID. Where this is optional, the use of a PUT request is strongly recommended.

## [2.1   GET /\_matrix/client/versions](https://matrix.org/docs/spec/client_server/r0.6.1#id175)

Gets the versions of the specification supported by the server.

Values will take the form rX.Y.Z.

Only the latest Z value will be reported for each supported X.Y value. i.e. if the server implements r0.0.0, r0.0.1, and r1.2.0, it will report r0.0.1 and r1.2.0.

The server may additionally advertise experimental features it supports through unstable\_features. These features should be namespaced and may optionally include version information within their name if desired. Features listed here are not for optionally toggling parts of the Matrix specification and should only be used to advertise support for a feature which has not yet landed in the spec. For example, a feature currently undergoing the proposal process may appear here and eventually be taken off this list once the feature lands in the spec and the server deems it reasonable to do so. Servers may wish to keep advertising features here after they've been released into the spec to give clients a chance to upgrade appropriately. Additionally, clients should avoid using unstable features in their stable releases.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

No parameters

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| versions | \[string\] | **Required.** The supported versions. |
| unstable\_features | \{string: boolean\} | Experimental features the server supports. Features not listed here, or the lack of this property all together, indicate that a feature is not supported. |

Example request:

GET /\_matrix/client/versions HTTP/1.1

Response:

**Status code 200:**

The versions supported by the server.

Example

\{
  "versions": \[
    "r0.0.1"
  \],
  "unstable\_features": \{
    "org.example.my\_feature": true
  \}
\}

# [3   Web Browser Clients](https://matrix.org/docs/spec/client_server/r0.6.1#id176)

It is realistic to expect that some clients will be written to be run within a web browser or similar environment. In these cases, the homeserver should respond to pre-flight requests and supply Cross-Origin Resource Sharing \(CORS\) headers on all requests.

Servers MUST expect that clients will approach them with OPTIONS requests, allowing clients to discover the CORS headers. All endpoints in this specification s upport the OPTIONS method, however the server MUST NOT perform any logic defined for the endpoints when approached with an OPTIONS request.

When a client approaches the server with a request, the server should respond with the CORS headers for that route. The recommended CORS headers to be returned by servers on all requests are:

Access-Control-Allow-Origin: \*
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: Origin, X-Requested-With, Content-Type, Accept, Authorization

# [4   Server Discovery](https://matrix.org/docs/spec/client_server/r0.6.1#id177)

In order to allow users to connect to a Matrix server without needing to explicitly specify the homeserver's URL or other parameters, clients SHOULD use an auto-discovery mechanism to determine the server's URL based on a user's Matrix ID. Auto-discovery should only be done at login time.

In this section, the following terms are used with specific meanings:

PROMPT

Retrieve the specific piece of information from the user in a way which fits within the existing client user experience, if the client is inclined to do so. Failure can take place instead if no good user experience for this is possible at this point.

IGNORE

Stop the current auto-discovery mechanism. If no more auto-discovery mechanisms are available, then the client may use other methods of determining the required parameters, such as prompting the user, or using default values.

FAIL\_PROMPT

Inform the user that auto-discovery failed due to invalid/empty data and PROMPT for the parameter.

FAIL\_ERROR

Inform the user that auto-discovery did not return any usable URLs. Do not continue further with the current login process. At this point, valid data was obtained, but no server is available to serve the client. No further guess should be attempted and the user should make a conscientious decision what to do next.

## [4.1   Well-known URI](https://matrix.org/docs/spec/client_server/r0.6.1#id178)

Note

Servers hosting the .well-known JSON file SHOULD offer CORS headers, as per the [CORS](https://matrix.org/docs/spec/client_server/r0.6.1#cors) section in this specification.

The .well-known method uses a JSON file at a predetermined location to specify parameter values. The flow for this method is as follows:

1.  Extract the server name from the user's Matrix ID by splitting the Matrix ID at the first colon.
2.  Extract the hostname from the server name.
3.  Make a GET request to https://hostname/.well-known/matrix/client.
    1.  If the returned status code is 404, then IGNORE.
    2.  If the returned status code is not 200, or the response body is empty, then FAIL\_PROMPT.
    3.  Parse the response body as a JSON object
     1.  If the content cannot be parsed, then FAIL\_PROMPT.
    4.  Extract the base\_url value from the m.homeserver property. This value is to be used as the base URL of the homeserver.
     1.  If this value is not provided, then FAIL\_PROMPT.
    5.  Validate the homeserver base URL:
     1.  Parse it as a URL. If it is not a URL, then FAIL\_ERROR.
     2.  Clients SHOULD validate that the URL points to a valid homeserver before accepting it by connecting to the [/\_matrix/client/versions](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-versions) endpoint, ensuring that it does not return an error, and parsing and validating that the data conforms with the expected response format. If any step in the validation fails, then FAIL\_ERROR. Validation is done as a simple check against configuration errors, in order to ensure that the discovered address points to a valid homeserver.
    6.  If the m.identity\_server property is present, extract the base\_url value for use as the base URL of the identity server. Validation for this URL is done as in the step above, but using /\_matrix/identity/api/v1 as the endpoint to connect to. If the m.identity\_server property is present, but does not have a base\_url value, then FAIL\_ERROR.

### [4.1.1   GET /.well-known/matrix/client](https://matrix.org/docs/spec/client_server/r0.6.1#id179)

Gets discovery information about the domain. The file may include additional keys, which MUST follow the Java package naming convention, e.g. com.example.myapp.property. This ensures property names are suitably namespaced for each application and reduces the risk of clashes.

Note that this endpoint is not necessarily handled by the homeserver, but by another webserver, to be used for discovering the homeserver URL.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

No parameters

Response format:

Discovery Information
| Parameter | Type | Description |
| --- | --- | --- |
| m.homeserver | Homeserver Information | **Required.** Used by clients to discover homeserver information. |
| m.identity\_server | Identity Server Information | Used by clients to discover identity server information. |

Homeserver Information
| Parameter | Type | Description |
| --- | --- | --- |
| base\_url | string | **Required.** The base URL for the homeserver for client-server connections. |

Identity Server Information
| Parameter | Type | Description |
| --- | --- | --- |
| base\_url | string | **Required.** The base URL for the identity server for client-server connections. |

Example request:

GET /.well-known/matrix/client HTTP/1.1

Responses:

**Status code 200:**

Server discovery information.

Example

\{
  "m.homeserver": \{
    "base\_url": "https://matrix.example.com"
  \},
  "m.identity\_server": \{
    "base\_url": "https://identity.example.com"
  \},
  "org.example.custom.property": \{
    "app\_url": "https://custom.app.example.org"
  \}
\}

**Status code 404:**

No server discovery information available.

# [5   Client Authentication](https://matrix.org/docs/spec/client_server/r0.6.1#id180)

Most API endpoints require the user to identify themselves by presenting previously obtained credentials in the form of an access\_token query parameter or through an Authorization Header of Bearer \$access\_token. An access token is typically obtained via the [Login](https://matrix.org/docs/spec/client_server/r0.6.1#login) or [Registration](https://matrix.org/docs/spec/client_server/r0.6.1#registration) processes.

Note

This specification does not mandate a particular format for the access token. Clients should treat it as an opaque byte sequence. Servers are free to choose an appropriate format. Server implementors may like to investigate [macaroons](http://research.google.com/pubs/pub41892.html).

## [5.1   Using access tokens](https://matrix.org/docs/spec/client_server/r0.6.1#id181)

Access tokens may be provided in two ways, both of which the homeserver MUST support:

1.  Via a query string parameter, access\_token=TheTokenHere.
2.  Via a request header, Authorization: Bearer TheTokenHere.

Clients are encouraged to use the Authorization header where possible to prevent the access token being leaked in access/HTTP logs. The query string should only be used in cases where the Authorization header is inaccessible for the client.

When credentials are required but missing or invalid, the HTTP call will return with a status of 401 and the error code, M\_MISSING\_TOKEN or M\_UNKNOWN\_TOKEN respectively.

## [5.2   Relationship between access tokens and devices](https://matrix.org/docs/spec/client_server/r0.6.1#id182)

Client [devices](https://matrix.org/docs/spec/index.html#devices) are closely related to access tokens. Matrix servers should record which device each access token is assigned to, so that subsequent requests can be handled correctly.

By default, the [Login](https://matrix.org/docs/spec/client_server/r0.6.1#login) and [Registration](https://matrix.org/docs/spec/client_server/r0.6.1#registration) processes auto-generate a new device\_id. A client is also free to generate its own device\_id or, provided the user remains the same, reuse a device: in either case the client should pass the device\_id in the request body. If the client sets the device\_id, the server will invalidate any access token previously assigned to that device. There is therefore at most one active access token assigned to each device at any one time.

## [5.3   Soft logout](https://matrix.org/docs/spec/client_server/r0.6.1#id183)

When a request fails due to a 401 status code per above, the server can include an extra response parameter, soft\_logout, to indicate if the client's persisted information can be retained. This defaults to false, indicating that the server has destroyed the session. Any persisted state held by the client, such as encryption keys and device information, must not be reused and must be discarded.

When soft\_logout is true, the client can acquire a new access token by specifying the device ID it is already using to the login API. In most cases a soft\_logout: true response indicates that the user's session has expired on the server-side and the user simply needs to provide their credentials again.

In either case, the client's previously known access token will no longer function.

## [5.4   User-Interactive Authentication API](https://matrix.org/docs/spec/client_server/r0.6.1#id184)

### [5.4.1   Overview](https://matrix.org/docs/spec/client_server/r0.6.1#id185)

Some API endpoints require authentication that interacts with the user. The homeserver may provide many different ways of authenticating, such as user/password auth, login via a social network \(OAuth2\), login by confirming a token sent to their email address, etc. This specification does not define how homeservers should authorise their users but instead defines the standard interface which implementations should follow so that ANY client can login to ANY homeserver.

The process takes the form of one or more 'stages'. At each stage the client submits a set of data for a given authentication type and awaits a response from the server, which will either be a final success or a request to perform an additional stage. This exchange continues until the final success.

For each endpoint, a server offers one or more 'flows' that the client can use to authenticate itself. Each flow comprises a series of stages, as described above. The client is free to choose which flow it follows, however the flow's stages must be completed in order. Failing to follow the flows in order must result in an HTTP 401 response, as defined below. When all stages in a flow are complete, authentication is complete and the API call succeeds.

### [5.4.2   User-interactive API in the REST API](https://matrix.org/docs/spec/client_server/r0.6.1#id186)

In the REST API described in this specification, authentication works by the client and server exchanging JSON dictionaries. The server indicates what authentication data it requires via the body of an HTTP 401 response, and the client submits that authentication data via the auth request parameter.

A client should first make a request with no auth parameter [\[1\]](https://matrix.org/docs/spec/client_server/r0.6.1#id21). The homeserver returns an HTTP 401 response, with a JSON body, as follows:

HTTP/1.1 401 Unauthorized
Content-Type: application/json

\{
  "flows": \[
    \{
      "stages": \[ "example.type.foo", "example.type.bar" \]
    \},
    \{
      "stages": \[ "example.type.foo", "example.type.baz" \]
    \}
  \],
  "params": \{
      "example.type.baz": \{
          "example\_key": "foobar"
      \}
  \},
  "session": "xxxxxx"
\}

In addition to the flows, this object contains some extra information:

params

This section contains any information that the client will need to know in order to use a given type of authentication. For each authentication type presented, that type may be present as a key in this dictionary. For example, the public part of an OAuth client ID could be given here.

session

This is a session identifier that the client must pass back to the homeserver, if one is provided, in subsequent attempts to authenticate in the same API call.

The client then chooses a flow and attempts to complete the first stage. It does this by resubmitting the same request with the addition of an auth key in the object that it submits. This dictionary contains a type key whose value is the name of the authentication type that the client is attempting to complete. It must also contain a session key with the value of the session key given by the homeserver, if one was given. It also contains other keys dependent on the auth type being attempted. For example, if the client is attempting to complete auth type example.type.foo, it might submit something like this:

POST /\_matrix/client/r0/endpoint HTTP/1.1
Content-Type: application/json

\{
  "a\_request\_parameter": "something",
  "another\_request\_parameter": "something else",
  "auth": \{
      "type": "example.type.foo",
      "session": "xxxxxx",
      "example\_credential": "verypoorsharedsecret"
  \}
\}

If the homeserver deems the authentication attempt to be successful but still requires more stages to be completed, it returns HTTP status 401 along with the same object as when no authentication was attempted, with the addition of the completed key which is an array of auth types the client has completed successfully:

HTTP/1.1 401 Unauthorized
Content-Type: application/json

\{
  "completed": \[ "example.type.foo" \],
  "flows": \[
    \{
      "stages": \[ "example.type.foo", "example.type.bar" \]
    \},
    \{
      "stages": \[ "example.type.foo", "example.type.baz" \]
    \}
  \],
  "params": \{
      "example.type.baz": \{
          "example\_key": "foobar"
      \}
  \},
  "session": "xxxxxx"
\}

Individual stages may require more than one request to complete, in which case the response will be as if the request was unauthenticated with the addition of any other keys as defined by the auth type.

If the homeserver decides that an attempt on a stage was unsuccessful, but the client may make a second attempt, it returns the same HTTP status 401 response as above, with the addition of the standard errcode and error fields describing the error. For example:

HTTP/1.1 401 Unauthorized
Content-Type: application/json

\{
  "errcode": "M\_FORBIDDEN",
  "error": "Invalid password",
  "completed": \[ "example.type.foo" \],
  "flows": \[
    \{
      "stages": \[ "example.type.foo", "example.type.bar" \]
    \},
    \{
      "stages": \[ "example.type.foo", "example.type.baz" \]
    \}
  \],
  "params": \{
      "example.type.baz": \{
          "example\_key": "foobar"
      \}
  \},
  "session": "xxxxxx"
\}

If the request fails for a reason other than authentication, the server returns an error message in the standard format. For example:

HTTP/1.1 400 Bad request
Content-Type: application/json

\{
  "errcode": "M\_EXAMPLE\_ERROR",
  "error": "Something was wrong"
\}

If the client has completed all stages of a flow, the homeserver performs the API call and returns the result as normal. Completed stages cannot be retried by clients, therefore servers must return either a 401 response with the completed stages, or the result of the API call if all stages were completed when a client retries a stage.

Some authentication types may be completed by means other than through the Matrix client, for example, an email confirmation may be completed when the user clicks on the link in the email. In this case, the client retries the request with an auth dict containing only the session key. The response to this will be the same as if the client were attempting to complete an auth state normally, i.e. the request will either complete or request auth, with the presence or absence of that auth type in the 'completed' array indicating whether that stage is complete.

<table class="docutils footnote" frame="void" id="id21" rules="none"><colgroup><col class="label"> <col> </colgroup><tbody valign="top"><tr><td class="label"><a class="fn-backref" href="https://matrix.org/docs/spec/client_server/r0.6.1#id20">[1]</a></td><td>A request to an endpoint that uses User-Interactive Authentication never succeeds without auth. Homeservers may allow requests that don't require auth by offering a stage with only the <tt class="docutils literal">m.login.dummy</tt> auth type, but they must still give a 401 response to requests with no auth data.</td></tr></tbody></table>

### [5.4.3   Example](https://matrix.org/docs/spec/client_server/r0.6.1#id187)

At a high level, the requests made for an API call completing an auth flow with three stages will resemble the following diagram:

 \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_
|       Stage 0         |
| No auth               |
|  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  |
| |\_Request\_1\_\_\_\_\_\_\_\_\_| | \<-- Returns "session" key which is used throughout.
|\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_|
          |
          |
 \_\_\_\_\_\_\_\_\_V\_\_\_\_\_\_\_\_\_\_\_\_\_
|       Stage 1         |
| type: "\<auth type1>"  |
|  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  |
| |\_Request\_1\_\_\_\_\_\_\_\_\_| |
|\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_|
          |
          |
 \_\_\_\_\_\_\_\_\_V\_\_\_\_\_\_\_\_\_\_\_\_\_
|       Stage 2         |
| type: "\<auth type2>"  |
|  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  |
| |\_Request\_1\_\_\_\_\_\_\_\_\_| |
|  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  |
| |\_Request\_2\_\_\_\_\_\_\_\_\_| |
|  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  |
| |\_Request\_3\_\_\_\_\_\_\_\_\_| |
|\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_|
          |
          |
 \_\_\_\_\_\_\_\_\_V\_\_\_\_\_\_\_\_\_\_\_\_\_
|       Stage 3         |
| type: "\<auth type3>"  |
|  \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_  |
| |\_Request\_1\_\_\_\_\_\_\_\_\_| | \<-- Returns API response
|\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_|

### [5.4.4   Authentication types](https://matrix.org/docs/spec/client_server/r0.6.1#id188)

This specification defines the following auth types:

* m.login.password
* m.login.recaptcha
* m.login.oauth2
* m.login.sso
* m.login.email.identity
* m.login.msisdn
* m.login.token
* m.login.dummy

#### [5.4.4.1   Password-based](https://matrix.org/docs/spec/client_server/r0.6.1#id189)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.password</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">The client submits an identifier and secret password, both sent in plain-text.</td></tr></tbody></table>

To use this authentication type, clients should submit an auth dict as follows:

\{
  "type": "m.login.password",
  "identifier": \{
    ...
  \},
  "password": "\<password>",
  "session": "\<session ID>"
\}

where the identifier property is a user identifier object, as described in [Identifier types](https://matrix.org/docs/spec/client_server/r0.6.1#identifier-types).

For example, to authenticate using the user's Matrix ID, clients would submit:

\{
  "type": "m.login.password",
  "identifier": \{
    "type": "m.id.user",
    "user": "\<user\_id or user localpart>"
  \},
  "password": "\<password>",
  "session": "\<session ID>"
\}

Alternatively reply using a 3PID bound to the user's account on the homeserver using the [/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid) API rather then giving the user explicitly as follows:

\{
  "type": "m.login.password",
  "identifier": \{
    "type": "m.id.thirdparty",
    "medium": "\<The medium of the third party identifier.>",
    "address": "\<The third party address of the user>"
  \},
  "password": "\<password>",
  "session": "\<session ID>"
\}

In the case that the homeserver does not know about the supplied 3PID, the homeserver must respond with 403 Forbidden.

#### [5.4.4.2   Google ReCaptcha](https://matrix.org/docs/spec/client_server/r0.6.1#id190)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.recaptcha</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">The user completes a Google ReCaptcha 2.0 challenge</td></tr></tbody></table>

To use this authentication type, clients should submit an auth dict as follows:

\{
  "type": "m.login.recaptcha",
  "response": "\<captcha response>",
  "session": "\<session ID>"
\}

#### [5.4.4.3   Token-based](https://matrix.org/docs/spec/client_server/r0.6.1#id191)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.token</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">The client submits a login token.</td></tr></tbody></table>

To use this authentication type, clients should submit an auth dict as follows:

\{
  "type": "m.login.token",
  "token": "\<token>",
  "txn\_id": "\<client generated nonce>",
  "session": "\<session ID>"
\}

A client may receive a login token via some external service, such as email or SMS. Note that a login token is separate from an access token, the latter providing general authentication to various API endpoints.

Additionally, the server must encode the user ID in the token; there is therefore no need for the client to submit a separate username.

The txn\_id should be a random string generated by the client for the request. The same txn\_id should be used if retrying the request. The txn\_id may be used by the server to disallow other devices from using the token, thus providing "single use" tokens while still allowing the device to retry the request. This would be done by tying the token to the txn\_id server side, as well as potentially invalidating the token completely once the device has successfully logged in \(e.g. when we receive a request from the newly provisioned access\_token\).

#### [5.4.4.4   OAuth2-based](https://matrix.org/docs/spec/client_server/r0.6.1#id192)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.oauth2</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">Authentication is supported via OAuth2 URLs. This login consists of multiple requests.</td></tr><tr class="field"><th class="field-name">Parameters:</th><td class="field-body"><tt class="docutils literal">uri</tt>: Authorization Request URI OR service selection URI. Both contain an encoded <tt class="docutils literal">redirect URI</tt>.</td></tr></tbody></table>

The homeserver acts as a 'confidential' client for the purposes of OAuth2. If the uri is a service selection URI, it MUST point to a webpage which prompts the user to choose which service to authorize with. On selection of a service, this MUST link through to an Authorization Request URI. If there is only one service which the homeserver accepts when logging in, this indirection can be skipped and the "uri" key can be the Authorization Request URI.

The client then visits the Authorization Request URI, which then shows the OAuth2 Allow/Deny prompt. Hitting 'Allow' redirects to the redirect URI with the auth code. Homeservers can choose any path for the redirect URI. Once the OAuth flow has completed, the client retries the request with the session only, as above.

#### [5.4.4.5   Single Sign-On](https://matrix.org/docs/spec/client_server/r0.6.1#id193)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.sso</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">Authentication is supported by authorising with an external single sign-on provider.</td></tr></tbody></table>

A client wanting to complete authentication using SSO should use the [Fallback](https://matrix.org/docs/spec/client_server/r0.6.1#fallback) authentication flow by opening a browser window for /\_matrix/client/r0/auth/m.login.sso/fallback/web\?session=\<...> with the session parameter set to the session ID provided by the server.

The homeserver should return a page which asks for the user's confirmation before proceeding. For example, the page could say words to the effect of:

> A client is trying to remove a device/add an email address/take over your account. To confirm this action, re-authenticate with single sign-on. If you did not expect this, your account may be compromised\!

Once the user has confirmed they should be redirected to the single sign-on provider's login page. Once the provider has validated the user, the browser is redirected back to the homeserver.

The homeserver then validates the response from the single sign-on provider and updates the user-interactive authentication session to mark the single sign-on stage has been completed. The browser is shown the fallback authentication completion page.

Once the flow has completed, the client retries the request with the session only, as above.

#### [5.4.4.6   Email-based \(identity / homeserver\)](https://matrix.org/docs/spec/client_server/r0.6.1#id194)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.email.identity</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">Authentication is supported by authorising an email address with an identity server, or homeserver if supported.</td></tr></tbody></table>

Prior to submitting this, the client should authenticate with an identity server \(or homeserver\). After authenticating, the session information should be submitted to the homeserver.

To use this authentication type, clients should submit an auth dict as follows:

\{
  "type": "m.login.email.identity",
  "threepidCreds": \[
    \{
      "sid": "\<identity server session id>",
      "client\_secret": "\<identity server client secret>",
      "id\_server": "\<url of identity server authed with, e.g. 'matrix.org:8090'>",
      "id\_access\_token": "\<access token previously registered with the identity server>"
    \}
  \],
  "session": "\<session ID>"
\}

Note that id\_server \(and therefore id\_access\_token\) is optional if the /requestToken request did not include them.

#### [5.4.4.7   Phone number/MSISDN-based \(identity / homeserver\)](https://matrix.org/docs/spec/client_server/r0.6.1#id195)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.msisdn</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">Authentication is supported by authorising a phone number with an identity server, or homeserver if supported.</td></tr></tbody></table>

Prior to submitting this, the client should authenticate with an identity server \(or homeserver\). After authenticating, the session information should be submitted to the homeserver.

To use this authentication type, clients should submit an auth dict as follows:

\{
  "type": "m.login.msisdn",
  "threepidCreds": \[
    \{
      "sid": "\<identity server session id>",
      "client\_secret": "\<identity server client secret>",
      "id\_server": "\<url of identity server authed with, e.g. 'matrix.org:8090'>",
      "id\_access\_token": "\<access token previously registered with the identity server>"
    \}
  \],
  "session": "\<session ID>"
\}

Note that id\_server \(and therefore id\_access\_token\) is optional if the /requestToken request did not include them.

#### [5.4.4.8   Dummy Auth](https://matrix.org/docs/spec/client_server/r0.6.1#id196)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.login.dummy</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">Dummy authentication always succeeds and requires no extra parameters. Its purpose is to allow servers to not require any form of User-Interactive Authentication to perform a request. It can also be used to differentiate flows where otherwise one flow would be a subset of another flow. eg. if a server offers flows <tt class="docutils literal">m.login.recaptcha</tt> and <tt class="docutils literal">m.login.recaptcha, m.login.email.identity</tt> and the client completes the recaptcha stage first, the auth would succeed with the former flow, even if the client was intending to then complete the email auth stage. A server can instead send flows <tt class="docutils literal">m.login.recaptcha, m.login.dummy</tt> and <tt class="docutils literal">m.login.recaptcha, m.login.email.identity</tt> to fix the ambiguity.</td></tr></tbody></table>

To use this authentication type, clients should submit an auth dict with just the type and session, if provided:

\{
  "type": "m.login.dummy",
  "session": "\<session ID>"
\}

### [5.4.5   Fallback](https://matrix.org/docs/spec/client_server/r0.6.1#id197)

Clients cannot be expected to be able to know how to process every single login type. If a client does not know how to handle a given login type, it can direct the user to a web browser with the URL of a fallback page which will allow the user to complete that login step out-of-band in their web browser. The URL it should open is:

/\_matrix/client/r0/auth/\<auth type>/fallback/web\?session=\<session ID>

Where auth type is the type name of the stage it is attempting and session ID is the ID of the session given by the homeserver.

This MUST return an HTML page which can perform this authentication stage. This page must use the following JavaScript when the authentication has been completed:

if \(window.onAuthDone\) \{
    window.onAuthDone\(\);
\} else if \(window.opener \&\& window.opener.postMessage\) \{
    window.opener.postMessage\("authDone", "\*"\);
\}

This allows the client to either arrange for the global function onAuthDone to be defined in an embedded browser, or to use the HTML5 [cross-document messaging](https://www.w3.org/TR/webmessaging/#web-messaging) API, to receive a notification that the authentication stage has been completed.

Once a client receives the notificaton that the authentication stage has been completed, it should resubmit the request with an auth dict with just the session ID:

\{
  "session": "\<session ID>"
\}

#### [5.4.5.1   Example](https://matrix.org/docs/spec/client_server/r0.6.1#id198)

A client webapp might use the following javascript to open a popup window which will handle unknown login types:

/\*\*
 \* Arguments:
 \*     homeserverUrl: the base url of the homeserver \(eg "https://matrix.org"\)
 \*
 \*     apiEndpoint: the API endpoint being used \(eg
 \*        "/\_matrix/client/r0/account/password"\)
 \*
 \*     loginType: the loginType being attempted \(eg "m.login.recaptcha"\)
 \*
 \*     sessionID: the session ID given by the homeserver in earlier requests
 \*
 \*     onComplete: a callback which will be called with the results of the request
 \*/
function unknownLoginType\(homeserverUrl, apiEndpoint, loginType, sessionID, onComplete\) \{
    var popupWindow;

    var eventListener \= function\(ev\) \{
        // check it's the right message from the right place.
        if \(ev.data \!== "authDone" || ev.origin \!== homeserverUrl\) \{
            return;
        \}

        // close the popup
        popupWindow.close\(\);
        window.removeEventListener\("message", eventListener\);

        // repeat the request
        var requestBody \= \{
            auth: \{
                session: sessionID,
            \},
        \};

        request\(\{
            method:'POST', url:apiEndpint, json:requestBody,
        \}, onComplete\);
    \};

    window.addEventListener\("message", eventListener\);

    var url \= homeserverUrl +
        "/\_matrix/client/r0/auth/" +
        encodeURIComponent\(loginType\) +
        "/fallback/web\?session=" +
        encodeURIComponent\(sessionID\);

   popupWindow \= window.open\(url\);
\}

### [5.4.6   Identifier types](https://matrix.org/docs/spec/client_server/r0.6.1#id199)

Some authentication mechanisms use a user identifier object to identify a user. The user identifier object has a type field to indicate the type of identifier being used, and depending on the type, has other fields giving the information required to identify the user as described below.

This specification defines the following identifier types:

* m.id.user
* m.id.thirdparty
* m.id.phone

#### [5.4.6.1   Matrix User ID](https://matrix.org/docs/spec/client_server/r0.6.1#id200)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.id.user</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">The user is identified by their Matrix ID.</td></tr></tbody></table>

A client can identify a user using their Matrix ID. This can either be the fully qualified Matrix user ID, or just the localpart of the user ID.

"identifier": \{
  "type": "m.id.user",
  "user": "\<user\_id or user localpart>"
\}

#### [5.4.6.2   Third-party ID](https://matrix.org/docs/spec/client_server/r0.6.1#id201)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.id.thirdparty</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">The user is identified by a third-party identifier in canonicalised form.</td></tr></tbody></table>

A client can identify a user using a 3PID associated with the user's account on the homeserver, where the 3PID was previously associated using the [/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid) API. See the [3PID Types](https://matrix.org/docs/spec/appendices.html#pid-types) Appendix for a list of Third-party ID media.

"identifier": \{
  "type": "m.id.thirdparty",
  "medium": "\<The medium of the third party identifier>",
  "address": "\<The canonicalised third party address of the user>"
\}

#### [5.4.6.3   Phone number](https://matrix.org/docs/spec/client_server/r0.6.1#id202)

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Type:</th><td class="field-body"><tt class="docutils literal">m.id.phone</tt></td></tr><tr class="field"><th class="field-name">Description:</th><td class="field-body">The user is identified by a phone number.</td></tr></tbody></table>

A client can identify a user using a phone number associated with the user's account, where the phone number was previously associated using the [/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid) API. The phone number can be passed in as entered by the user; the homeserver will be responsible for canonicalising it. If the client wishes to canonicalise the phone number, then it can use the m.id.thirdparty identifier type with a medium of msisdn instead.

"identifier": \{
  "type": "m.id.phone",
  "country": "\<The country that the phone number is from>",
  "phone": "\<The phone number>"
\}

The country is the two-letter uppercase ISO-3166-1 alpha-2 country code that the number in phone should be parsed as if it were dialled from.

## [5.5   Login](https://matrix.org/docs/spec/client_server/r0.6.1#id203)

A client can obtain access tokens using the /login API.

Note that this endpoint does not currently use the user-interactive authentication API.

For a simple username/password login, clients should submit a /login request as follows:

\{
  "type": "m.login.password",
  "identifier": \{
    "type": "m.id.user",
    "user": "\<user\_id or user localpart>"
  \},
  "password": "\<password>"
\}

Alternatively, a client can use a 3PID bound to the user's account on the homeserver using the [/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-account-3pid) API rather then giving the user explicitly, as follows:

\{
  "type": "m.login.password",
  "identifier": \{
    "medium": "\<The medium of the third party identifier>",
    "address": "\<The canonicalised third party address of the user>"
  \},
  "password": "\<password>"
\}

In the case that the homeserver does not know about the supplied 3PID, the homeserver must respond with 403 Forbidden.

To log in using a login token, clients should submit a /login request as follows:

\{
  "type": "m.login.token",
  "token": "\<login token>"
\}

As with [token-based](https://matrix.org/docs/spec/client_server/r0.6.1#token-based) interactive login, the token must encode the user ID. In the case that the token is not valid, the homeserver must respond with 403 Forbidden and an error code of M\_FORBIDDEN.

If the homeserver advertises m.login.sso as a viable flow, and the client supports it, the client should redirect the user to the /redirect endpoint for [Single Sign-On](https://matrix.org/docs/spec/client_server/r0.6.1#sso-client-login). After authentication is complete, the client will need to submit a /login request matching m.login.token.

### [5.5.1   GET /\_matrix/client/r0/login](https://matrix.org/docs/spec/client_server/r0.6.1#id204)

Gets the homeserver's supported login types to authenticate users. Clients should pick one of these and supply it as the type when logging in.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

No parameters

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| flows | \[LoginFlow\] | The homeserver's supported login types |

LoginFlow
| Parameter | Type | Description |
| --- | --- | --- |
| type | string | The login type. This is supplied as the type when logging in. |

Example request:

GET /\_matrix/client/r0/login HTTP/1.1

Responses:

**Status code 200:**

The login types the homeserver supports

Example

\{
  "flows": \[
    \{
      "type": "m.login.password"
    \}
  \]
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.5.2   POST /\_matrix/client/r0/login](https://matrix.org/docs/spec/client_server/r0.6.1#id205)

Authenticates the user, and issues an access token they can use to authorize themself in subsequent requests.

If the client does not supply a device\_id, the server must auto-generate one.

The returned access token must be associated with the device\_id supplied by the client or generated by the server. The server may invalidate any access token previously associated with that device. See [Relationship between access tokens and devices](https://matrix.org/docs/spec/client_server/r0.6.1#relationship-between-access-tokens-and-devices).

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| type | enum | **Required.** The login type being used. One of: \["m.login.password", "m.login.token"\] |
| identifier | User identifier | Identification information for the user. |
| user | string | The fully qualified user ID or just local part of the user ID, to log in. Deprecated in favour of identifier. |
| medium | string | When logging in using a third party identifier, the medium of the identifier. Must be 'email'. Deprecated in favour of identifier. |
| address | string | Third party identifier for the user. Deprecated in favour of identifier. |
| password | string | Required when type is m.login.password. The user's password. |
| token | string | Required when type is m.login.token. Part of [Token-based](https://matrix.org/docs/spec/client_server/r0.6.1#token-based) login. |
| device\_id | string | ID of the client device. If this does not correspond to a known client device, a new device will be created. The server will auto-generate a device\_id if this is not specified. |
| initial\_device\_display\_name | string | A display name to assign to the newly-created device. Ignored if device\_id corresponds to a known device. |

User identifier
| Parameter | Type | Description |
| --- | --- | --- |
| type | string | **Required.** The type of identification. See [Identifier types](https://matrix.org/docs/spec/client_server/r0.6.1#identifier-types) for supported values and additional property descriptions. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| user\_id | string | The fully-qualified Matrix ID that has been registered. |
| access\_token | string | An access token for the account. This access token can then be used to authorize other requests. |
| home\_server | string | 
The server\_name of the homeserver on which the account has been registered.

**Deprecated**. Clients should extract the server\_name from user\_id \(by splitting at the first colon\) if they require it. Note also that homeserver is not spelt this way.

 |
| device\_id | string | ID of the logged-in device. Will be the same as the corresponding parameter in the request, if one was specified. |
| well\_known | Discovery Information | Optional client configuration provided by the server. If present, clients SHOULD use the provided object to reconfigure themselves, optionally validating the URLs within. This object takes the same form as the one returned from .well-known autodiscovery. |

Discovery Information
| Parameter | Type | Description |
| --- | --- | --- |
| m.homeserver | Homeserver Information | **Required.** Used by clients to discover homeserver information. |
| m.identity\_server | Identity Server Information | Used by clients to discover identity server information. |

Homeserver Information
| Parameter | Type | Description |
| --- | --- | --- |
| base\_url | string | **Required.** The base URL for the homeserver for client-server connections. |

Identity Server Information
| Parameter | Type | Description |
| --- | --- | --- |
| base\_url | string | **Required.** The base URL for the identity server for client-server connections. |

Example request:

POST /\_matrix/client/r0/login HTTP/1.1
Content-Type: application/json

\{
  "type": "m.login.password",
  "identifier": \{
    "type": "m.id.user",
    "user": "cheeky\_monkey"
  \},
  "password": "ilovebananas",
  "initial\_device\_display\_name": "Jungle Phone"
\}

Responses:

**Status code 200:**

The user has been authenticated.

Example

\{
  "user\_id": "\@cheeky\_monkey:matrix.org",
  "access\_token": "abc123",
  "device\_id": "GHTYAJCE",
  "well\_known": \{
    "m.homeserver": \{
      "base\_url": "https://example.org"
    \},
    "m.identity\_server": \{
      "base\_url": "https://id.example.org"
    \}
  \}
\}

**Status code 400:**

Part of the request was invalid. For example, the login type may not be recognised.

Example

\{
  "errcode": "M\_UNKNOWN",
  "error": "Bad login type."
\}

**Status code 403:**

The login attempt failed. This can include one of the following error codes:

* M\_FORBIDDEN: The provided authentication data was incorrect.
* M\_USER\_DEACTIVATED: The user has been deactivated.

Example

\{
  "errcode": "M\_FORBIDDEN"
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.5.3   POST /\_matrix/client/r0/logout](https://matrix.org/docs/spec/client_server/r0.6.1#id206)

Invalidates an existing access token, so that it can no longer be used for authorization. The device associated with the access token is also deleted. [Device keys](https://matrix.org/docs/spec/client_server/r0.6.1#device-keys) for the device are deleted alongside the device.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

No parameters

Example request:

POST /\_matrix/client/r0/logout HTTP/1.1

Response:

**Status code 200:**

The access token used in the request was succesfully invalidated.

Example

\{\}

### [5.5.4   POST /\_matrix/client/r0/logout/all](https://matrix.org/docs/spec/client_server/r0.6.1#id207)

Invalidates all access tokens for a user, so that they can no longer be used for authorization. This includes the access token that made this request. All devices for the user are also deleted. [Device keys](https://matrix.org/docs/spec/client_server/r0.6.1#device-keys) for the device are deleted alongside the device.

This endpoint does not require UI authorization because UI authorization is designed to protect against attacks where the someone gets hold of a single access token then takes over the account. This endpoint invalidates all access tokens for the user, including the token used in the request, and therefore the attacker is unable to take over the account in this way.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

No parameters

Example request:

POST /\_matrix/client/r0/logout/all HTTP/1.1

Response:

**Status code 200:**

The user's access tokens were succesfully invalidated.

Example

\{\}

### [5.5.5   Login Fallback](https://matrix.org/docs/spec/client_server/r0.6.1#id208)

If a client does not recognize any or all login flows it can use the fallback login API:

GET /\_matrix/static/client/login/

This returns an HTML and JavaScript page which can perform the entire login process. The page will attempt to call the JavaScript function window.onLogin when login has been successfully completed.

## [5.6   Account registration and management](https://matrix.org/docs/spec/client_server/r0.6.1#id209)

### [5.6.1   POST /\_matrix/client/r0/register](https://matrix.org/docs/spec/client_server/r0.6.1#id210)

This API endpoint uses the [User-Interactive Authentication API](https://matrix.org/docs/spec/client_server/r0.6.1#user-interactive-authentication-api), except in the cases where a guest account is being registered.

Register for an account on this homeserver.

There are two kinds of user account:

* user accounts. These accounts may use the full API described in this specification.
* guest accounts. These accounts may have limited permissions and may not be supported by all servers.

If registration is successful, this endpoint will issue an access token the client can use to authorize itself in subsequent requests.

If the client does not supply a device\_id, the server must auto-generate one.

The server SHOULD register an account with a User ID based on the username provided, if any. Note that the grammar of Matrix User ID localparts is restricted, so the server MUST either map the provided username onto a user\_id in a logical manner, or reject usernames which do not comply to the grammar, with M\_INVALID\_USERNAME.

Matrix clients MUST NOT assume that localpart of the registered user\_id matches the provided username.

The returned access token must be associated with the device\_id supplied by the client or generated by the server. The server may invalidate any access token previously associated with that device. See [Relationship between access tokens and devices](https://matrix.org/docs/spec/client_server/r0.6.1#relationship-between-access-tokens-and-devices).

When registering a guest account, all parameters in the request body with the exception of initial\_device\_display\_name MUST BE ignored by the server. The server MUST pick a device\_id for the account regardless of input.

Any user ID returned by this API must conform to the grammar given in the [Matrix specification](https://matrix.org/docs/spec/appendices.html#user-identifiers).

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _query parameters_ |
| kind | enum | The kind of account to register. Defaults to user. One of: \["guest", "user"\] |
| _JSON body parameters_ |
| auth | Authentication Data | Additional authentication information for the user-interactive authentication API. Note that this information is _not_ used to define how the registered user should be authenticated, but is instead used to authenticate the register call itself. |
| username | string | The basis for the localpart of the desired Matrix ID. If omitted, the homeserver MUST generate a Matrix ID local part. |
| password | string | The desired password for the account. |
| device\_id | string | ID of the client device. If this does not correspond to a known client device, a new device will be created. The server will auto-generate a device\_id if this is not specified. |
| initial\_device\_display\_name | string | A display name to assign to the newly-created device. Ignored if device\_id corresponds to a known device. |
| inhibit\_login | boolean | If true, an access\_token and device\_id should not be returned from this call, therefore preventing an automatic login. Defaults to false. |

Authentication Data
| Parameter | Type | Description |
| --- | --- | --- |
| type | string | **Required.** The login type that the client is attempting to complete. |
| session | string | The value of the session key given by the homeserver. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| user\_id | string | 
**Required.** The fully-qualified Matrix user ID \(MXID\) that has been registered.

Any user ID returned by this API must conform to the grammar given in the [Matrix specification](https://matrix.org/docs/spec/appendices.html#user-identifiers).

 |
| access\_token | string | An access token for the account. This access token can then be used to authorize other requests. Required if the inhibit\_login option is false. |
| home\_server | string | 

The server\_name of the homeserver on which the account has been registered.

**Deprecated**. Clients should extract the server\_name from user\_id \(by splitting at the first colon\) if they require it. Note also that homeserver is not spelt this way.

 |
| device\_id | string | ID of the registered device. Will be the same as the corresponding parameter in the request, if one was specified. Required if the inhibit\_login option is false. |

Example request:

POST /\_matrix/client/r0/register\?kind=user HTTP/1.1
Content-Type: application/json

\{
  "auth": \{
    "type": "example.type.foo",
    "session": "xxxxx",
    "example\_credential": "verypoorsharedsecret"
  \},
  "username": "cheeky\_monkey",
  "password": "ilovebananas",
  "device\_id": "GHTYAJCE",
  "initial\_device\_display\_name": "Jungle Phone",
  "inhibit\_login": false
\}

Responses:

**Status code 200:**

The account has been registered.

Example

\{
  "user\_id": "\@cheeky\_monkey:matrix.org",
  "access\_token": "abc123",
  "device\_id": "GHTYAJCE"
\}

**Status code 400:**

Part of the request was invalid. This may include one of the following error codes:

* M\_USER\_IN\_USE : The desired user ID is already taken.
* M\_INVALID\_USERNAME : The desired user ID is not a valid user name.
* M\_EXCLUSIVE : The desired user ID is in the exclusive namespace claimed by an application service.

These errors may be returned at any stage of the registration process, including after authentication if the requested user ID was registered whilst the client was performing authentication.

Homeservers MUST perform the relevant checks and return these codes before performing User-Interactive Authentication, although they may also return them after authentication is completed if, for example, the requested user ID was registered whilst the client was performing authentication.

Example

\{
  "errcode": "M\_USER\_IN\_USE",
  "error": "Desired user ID is already taken."
\}

**Status code 401:**

The homeserver requires additional authentication information.

Example

\{
  "flows": \[
    \{
      "stages": \[
        "example.type.foo"
      \]
    \}
  \],
  "params": \{
    "example.type.baz": \{
      "example\_key": "foobar"
    \}
  \},
  "session": "xxxxxxyz",
  "completed": \[
    "example.type.foo"
  \]
\}

**Status code 403:**

The homeserver does not permit registering the account. This response can be used to identify that a particular kind of account is not allowed, or that registration is generally not supported by the homeserver.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "Registration is disabled"
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.6.2   POST /\_matrix/client/r0/register/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#id211)

The homeserver must check that the given email address is **not** already associated with an account on this homeserver. The homeserver should validate the email itself, either by sending a validation email itself or by using a service it has control over.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| client\_secret | string | **Required.** A unique string generated by the client, and used to identify the validation attempt. It must be a string consisting of the characters \[0-9a-zA-Z.=\_-\]. Its length must not exceed 255 characters and it must not be empty. |
| email | string | **Required.** The email address to validate. |
| send\_attempt | integer | **Required.** The server will only send an email if the send\_attempt is a number greater than the most recent one which it has seen, scoped to that email + client\_secret pair. This is to avoid repeatedly sending the same email in the case of request retries between the POSTing user and the identity server. The client should increment this value if they desire a new email \(e.g. a reminder\) to be sent. If they do not, the server should respond with success but not resend the email. |
| next\_link | string | Optional. When the validation is completed, the identity server will redirect the user to this URL. This option is ignored when submitting 3PID validation information through a POST request. |
| id\_server | string | 
The hostname of the identity server to communicate with. May optionally include a port. This parameter is ignored when the homeserver handles 3PID verification.

This parameter is deprecated with a plan to be removed in a future specification version for /account/password and /register requests.

 |
| id\_access\_token | string | 

An access token previously registered with the identity server. Servers can treat this as optional to distinguish between r0.5-compatible clients and this specification version.

Required if an id\_server is supplied.

 |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| sid | string | **Required.** The session ID. Session IDs are opaque strings that must consist entirely of the characters \[0-9a-zA-Z.=\_-\]. Their length must not exceed 255 characters and they must not be empty. |
| submit\_url | string | 
An optional field containing a URL where the client must submit the validation token to, with identical parameters to the Identity Service API's POST /validate/email/submitToken endpoint \(without the requirement for an access token\). The homeserver must send this token to the user \(if applicable\), who should then be prompted to provide it to the client.

If this field is not present, the client can assume that verification will happen without the client's involvement provided the homeserver advertises this specification version in the /versions response \(ie: r0.5.0\).

 |

Example request:

POST /\_matrix/client/r0/register/email/requestToken HTTP/1.1
Content-Type: application/json

\{
  "client\_secret": "monkeys\_are\_GREAT",
  "email": "alice\@example.org",
  "send\_attempt": 1,
  "next\_link": "https://example.org/congratulations.html",
  "id\_server": "id.example.com",
  "id\_access\_token": "string"
\}

Responses:

**Status code 200:**

An email has been sent to the specified address. Note that this may be an email containing the validation token or it may be informing the user of an error.

Example

\{
  "sid": "123abc",
  "submit\_url": "https://example.org/path/to/submitToken"
\}

**Status code 400:**

Part of the request was invalid. This may include one of the following error codes:

* M\_THREEPID\_IN\_USE : The email address is already registered to an account on this server. However, if the homeserver has the ability to send email, it is recommended that the server instead send an email to the user with instructions on how to reset their password. This prevents malicious parties from being able to determine if a given email address has an account on the homeserver in question.
* M\_SERVER\_NOT\_TRUSTED : The id\_server parameter refers to an identity server that is not trusted by this homeserver.

Example

\{
  "errcode": "M\_THREEPID\_IN\_USE",
  "error": "The specified address is already in use"
\}

**Status code 403:**

The homeserver does not permit the address to be bound.

Example

\{
  "errcode": "M\_THREEPID\_DENIED",
  "error": "Third party identifier is not allowed"
\}

### [5.6.3   POST /\_matrix/client/r0/register/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#id212)

The homeserver must check that the given phone number is **not** already associated with an account on this homeserver. The homeserver should validate the phone number itself, either by sending a validation message itself or by using a service it has control over.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| client\_secret | string | **Required.** A unique string generated by the client, and used to identify the validation attempt. It must be a string consisting of the characters \[0-9a-zA-Z.=\_-\]. Its length must not exceed 255 characters and it must not be empty. |
| country | string | **Required.** The two-letter uppercase ISO-3166-1 alpha-2 country code that the number in phone\_number should be parsed as if it were dialled from. |
| phone\_number | string | **Required.** The phone number to validate. |
| send\_attempt | integer | **Required.** The server will only send an SMS if the send\_attempt is a number greater than the most recent one which it has seen, scoped to that country + phone\_number + client\_secret triple. This is to avoid repeatedly sending the same SMS in the case of request retries between the POSTing user and the identity server. The client should increment this value if they desire a new SMS \(e.g. a reminder\) to be sent. |
| next\_link | string | Optional. When the validation is completed, the identity server will redirect the user to this URL. This option is ignored when submitting 3PID validation information through a POST request. |
| id\_server | string | 
The hostname of the identity server to communicate with. May optionally include a port. This parameter is ignored when the homeserver handles 3PID verification.

This parameter is deprecated with a plan to be removed in a future specification version for /account/password and /register requests.

 |
| id\_access\_token | string | 

An access token previously registered with the identity server. Servers can treat this as optional to distinguish between r0.5-compatible clients and this specification version.

Required if an id\_server is supplied.

 |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| sid | string | **Required.** The session ID. Session IDs are opaque strings that must consist entirely of the characters \[0-9a-zA-Z.=\_-\]. Their length must not exceed 255 characters and they must not be empty. |
| submit\_url | string | 
An optional field containing a URL where the client must submit the validation token to, with identical parameters to the Identity Service API's POST /validate/email/submitToken endpoint \(without the requirement for an access token\). The homeserver must send this token to the user \(if applicable\), who should then be prompted to provide it to the client.

If this field is not present, the client can assume that verification will happen without the client's involvement provided the homeserver advertises this specification version in the /versions response \(ie: r0.5.0\).

 |

Example request:

POST /\_matrix/client/r0/register/msisdn/requestToken HTTP/1.1
Content-Type: application/json

\{
  "client\_secret": "monkeys\_are\_GREAT",
  "country": "GB",
  "phone\_number": "07700900001",
  "send\_attempt": 1,
  "next\_link": "https://example.org/congratulations.html",
  "id\_server": "id.example.com",
  "id\_access\_token": "string"
\}

Responses:

**Status code 200:**

An SMS message has been sent to the specified phone number. Note that this may be an SMS message containing the validation token or it may be informing the user of an error.

Example

\{
  "sid": "123abc",
  "submit\_url": "https://example.org/path/to/submitToken"
\}

**Status code 400:**

Part of the request was invalid. This may include one of the following error codes:

* M\_THREEPID\_IN\_USE : The phone number is already registered to an account on this server. However, if the homeserver has the ability to send SMS message, it is recommended that the server instead send an SMS message to the user with instructions on how to reset their password. This prevents malicious parties from being able to determine if a given phone number has an account on the homeserver in question.
* M\_SERVER\_NOT\_TRUSTED : The id\_server parameter refers to an identity server that is not trusted by this homeserver.

Example

\{
  "errcode": "M\_THREEPID\_IN\_USE",
  "error": "The specified address is already in use"
\}

**Status code 403:**

The homeserver does not permit the address to be bound.

Example

\{
  "errcode": "M\_THREEPID\_DENIED",
  "error": "Third party identifier is not allowed"
\}

### [5.6.4   POST /\_matrix/client/r0/account/password](https://matrix.org/docs/spec/client_server/r0.6.1#id213)

Changes the password for an account on this homeserver.

This API endpoint uses the [User-Interactive Authentication API](https://matrix.org/docs/spec/client_server/r0.6.1#user-interactive-authentication-api) to ensure the user changing the password is actually the owner of the account.

An access token should be submitted to this endpoint if the client has an active session.

The homeserver may change the flows available depending on whether a valid access token is provided. The homeserver SHOULD NOT revoke the access token provided in the request. Whether other access tokens for the user are revoked depends on the request parameters.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| new\_password | string | **Required.** The new password for the account. |
| logout\_devices | boolean | 
Whether the user's other access tokens, and their associated devices, should be revoked if the request succeeds. Defaults to true.

When false, the server can still take advantage of [the soft logout method](https://matrix.org/docs/spec/client_server/r0.6.1#soft-logout) for the user's remaining devices.

 |
| auth | Authentication Data | Additional authentication information for the user-interactive authentication API. |

Authentication Data
| Parameter | Type | Description |
| --- | --- | --- |
| type | string | **Required.** The login type that the client is attempting to complete. |
| session | string | The value of the session key given by the homeserver. |

Example request:

POST /\_matrix/client/r0/account/password HTTP/1.1
Content-Type: application/json

\{
  "new\_password": "ihatebananas",
  "logout\_devices": true,
  "auth": \{
    "type": "example.type.foo",
    "session": "xxxxx",
    "example\_credential": "verypoorsharedsecret"
  \}
\}

Responses:

**Status code 200:**

The password has been changed.

Example

\{\}

**Status code 401:**

The homeserver requires additional authentication information.

Example

\{
  "flows": \[
    \{
      "stages": \[
        "example.type.foo"
      \]
    \}
  \],
  "params": \{
    "example.type.baz": \{
      "example\_key": "foobar"
    \}
  \},
  "session": "xxxxxxyz",
  "completed": \[
    "example.type.foo"
  \]
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.6.5   POST /\_matrix/client/r0/account/password/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#id214)

The homeserver must check that the given email address **is associated** with an account on this homeserver. This API should be used to request validation tokens when authenticating for the /account/password endpoint.

This API's parameters and response are identical to that of the [/register/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-register-email-requesttoken) endpoint, except that M\_THREEPID\_NOT\_FOUND may be returned if no account matching the given email address could be found. The server may instead send an email to the given address prompting the user to create an account. M\_THREEPID\_IN\_USE may not be returned.

The homeserver should validate the email itself, either by sending a validation email itself or by using a service it has control over.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| client\_secret | string | **Required.** A unique string generated by the client, and used to identify the validation attempt. It must be a string consisting of the characters \[0-9a-zA-Z.=\_-\]. Its length must not exceed 255 characters and it must not be empty. |
| email | string | **Required.** The email address to validate. |
| send\_attempt | integer | **Required.** The server will only send an email if the send\_attempt is a number greater than the most recent one which it has seen, scoped to that email + client\_secret pair. This is to avoid repeatedly sending the same email in the case of request retries between the POSTing user and the identity server. The client should increment this value if they desire a new email \(e.g. a reminder\) to be sent. If they do not, the server should respond with success but not resend the email. |
| next\_link | string | Optional. When the validation is completed, the identity server will redirect the user to this URL. This option is ignored when submitting 3PID validation information through a POST request. |
| id\_server | string | 
The hostname of the identity server to communicate with. May optionally include a port. This parameter is ignored when the homeserver handles 3PID verification.

This parameter is deprecated with a plan to be removed in a future specification version for /account/password and /register requests.

 |
| id\_access\_token | string | 

An access token previously registered with the identity server. Servers can treat this as optional to distinguish between r0.5-compatible clients and this specification version.

Required if an id\_server is supplied.

 |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| sid | string | **Required.** The session ID. Session IDs are opaque strings that must consist entirely of the characters \[0-9a-zA-Z.=\_-\]. Their length must not exceed 255 characters and they must not be empty. |
| submit\_url | string | 
An optional field containing a URL where the client must submit the validation token to, with identical parameters to the Identity Service API's POST /validate/email/submitToken endpoint \(without the requirement for an access token\). The homeserver must send this token to the user \(if applicable\), who should then be prompted to provide it to the client.

If this field is not present, the client can assume that verification will happen without the client's involvement provided the homeserver advertises this specification version in the /versions response \(ie: r0.5.0\).

 |

Example request:

POST /\_matrix/client/r0/account/password/email/requestToken HTTP/1.1
Content-Type: application/json

\{
  "client\_secret": "monkeys\_are\_GREAT",
  "email": "alice\@example.org",
  "send\_attempt": 1,
  "next\_link": "https://example.org/congratulations.html",
  "id\_server": "id.example.com",
  "id\_access\_token": "string"
\}

Responses:

**Status code 200:**

An email was sent to the given address.

Example

\{
  "sid": "123abc",
  "submit\_url": "https://example.org/path/to/submitToken"
\}

**Status code 400:**

The referenced third party identifier is not recognised by the homeserver, or the request was invalid. The error code M\_SERVER\_NOT\_TRUSTED can be returned if the server does not trust/support the identity server provided in the request.

Example

\{
  "errcode": "M\_THREEPID\_NOT\_FOUND",
  "error": "Email not found"
\}

**Status code 403:**

The homeserver does not allow the third party identifier as a contact option.

Example

\{
  "errcode": "M\_THREEPID\_DENIED",
  "error": "Third party identifier is not allowed"
\}

### [5.6.6   POST /\_matrix/client/r0/account/password/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#id215)

The homeserver must check that the given phone number **is associated** with an account on this homeserver. This API should be used to request validation tokens when authenticating for the /account/password endpoint.

This API's parameters and response are identical to that of the [/register/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-register-email-requesttoken) endpoint, except that M\_THREEPID\_NOT\_FOUND may be returned if no account matching the given phone number could be found. The server may instead send the SMS to the given phone number prompting the user to create an account. M\_THREEPID\_IN\_USE may not be returned.

The homeserver should validate the phone number itself, either by sending a validation message itself or by using a service it has control over.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| client\_secret | string | **Required.** A unique string generated by the client, and used to identify the validation attempt. It must be a string consisting of the characters \[0-9a-zA-Z.=\_-\]. Its length must not exceed 255 characters and it must not be empty. |
| country | string | **Required.** The two-letter uppercase ISO-3166-1 alpha-2 country code that the number in phone\_number should be parsed as if it were dialled from. |
| phone\_number | string | **Required.** The phone number to validate. |
| send\_attempt | integer | **Required.** The server will only send an SMS if the send\_attempt is a number greater than the most recent one which it has seen, scoped to that country + phone\_number + client\_secret triple. This is to avoid repeatedly sending the same SMS in the case of request retries between the POSTing user and the identity server. The client should increment this value if they desire a new SMS \(e.g. a reminder\) to be sent. |
| next\_link | string | Optional. When the validation is completed, the identity server will redirect the user to this URL. This option is ignored when submitting 3PID validation information through a POST request. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| sid | string | **Required.** The session ID. Session IDs are opaque strings that must consist entirely of the characters \[0-9a-zA-Z.=\_-\]. Their length must not exceed 255 characters and they must not be empty. |
| submit\_url | string | 
An optional field containing a URL where the client must submit the validation token to, with identical parameters to the Identity Service API's POST /validate/email/submitToken endpoint \(without the requirement for an access token\). The homeserver must send this token to the user \(if applicable\), who should then be prompted to provide it to the client.

If this field is not present, the client can assume that verification will happen without the client's involvement provided the homeserver advertises this specification version in the /versions response \(ie: r0.5.0\).

 |

Example request:

POST /\_matrix/client/r0/account/password/msisdn/requestToken HTTP/1.1
Content-Type: application/json

\{
  "client\_secret": "monkeys\_are\_GREAT",
  "country": "GB",
  "phone\_number": "07700900001",
  "send\_attempt": 1
\}

Responses:

**Status code 200:**

An SMS message was sent to the given phone number.

Example

\{
  "sid": "123abc",
  "submit\_url": "https://example.org/path/to/submitToken"
\}

**Status code 400:**

The referenced third party identifier is not recognised by the homeserver, or the request was invalid. The error code M\_SERVER\_NOT\_TRUSTED can be returned if the server does not trust/support the identity server provided in the request.

Example

\{
  "errcode": "M\_THREEPID\_NOT\_FOUND",
  "error": "Phone number not found"
\}

**Status code 403:**

The homeserver does not allow the third party identifier as a contact option.

Example

\{
  "errcode": "M\_THREEPID\_DENIED",
  "error": "Third party identifier is not allowed"
\}

### [5.6.7   POST /\_matrix/client/r0/account/deactivate](https://matrix.org/docs/spec/client_server/r0.6.1#id216)

Deactivate the user's account, removing all ability for the user to login again.

This API endpoint uses the [User-Interactive Authentication API](https://matrix.org/docs/spec/client_server/r0.6.1#user-interactive-authentication-api).

An access token should be submitted to this endpoint if the client has an active session.

The homeserver may change the flows available depending on whether a valid access token is provided.

Unlike other endpoints, this endpoint does not take an id\_access\_token parameter because the homeserver is expected to sign the request to the identity server instead.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| auth | Authentication Data | Additional authentication information for the user-interactive authentication API. |
| id\_server | string | The identity server to unbind all of the user's 3PIDs from. If not provided, the homeserver MUST use the id\_server that was originally use to bind each identifier. If the homeserver does not know which id\_server that was, it must return an id\_server\_unbind\_result of no-support. |

Authentication Data
| Parameter | Type | Description |
| --- | --- | --- |
| type | string | **Required.** The login type that the client is attempting to complete. |
| session | string | The value of the session key given by the homeserver. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| id\_server\_unbind\_result | enum | **Required.** An indicator as to whether or not the homeserver was able to unbind the user's 3PIDs from the identity server\(s\). success indicates that all identifiers have been unbound from the identity server while no-support indicates that one or more identifiers failed to unbind due to the identity server refusing the request or the homeserver being unable to determine an identity server to unbind from. This must be success if the homeserver has no identifiers to unbind for the user. One of: \["success", "no-support"\] |

Example request:

POST /\_matrix/client/r0/account/deactivate HTTP/1.1
Content-Type: application/json

\{
  "auth": \{
    "type": "example.type.foo",
    "session": "xxxxx",
    "example\_credential": "verypoorsharedsecret"
  \},
  "id\_server": "example.org"
\}

Responses:

**Status code 200:**

The account has been deactivated.

Example

\{
  "id\_server\_unbind\_result": "success"
\}

**Status code 401:**

The homeserver requires additional authentication information.

Example

\{
  "flows": \[
    \{
      "stages": \[
        "example.type.foo"
      \]
    \}
  \],
  "params": \{
    "example.type.baz": \{
      "example\_key": "foobar"
    \}
  \},
  "session": "xxxxxxyz",
  "completed": \[
    "example.type.foo"
  \]
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.6.8   GET /\_matrix/client/r0/register/available](https://matrix.org/docs/spec/client_server/r0.6.1#id217)

Checks to see if a username is available, and valid, for the server.

The server should check to ensure that, at the time of the request, the username requested is available for use. This includes verifying that an application service has not claimed the username and that the username fits the server's desired requirements \(for example, a server could dictate that it does not permit usernames with underscores\).

Matrix clients may wish to use this API prior to attempting registration, however the clients must also be aware that using this API does not normally reserve the username. This can mean that the username becomes unavailable between checking its availability and attempting to register it.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _query parameters_ |
| username | string | **Required.** The username to check the availability of. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| available | boolean | A flag to indicate that the username is available. This should always be true when the server replies with 200 OK. |

Example request:

GET /\_matrix/client/r0/register/available\?username=my\_cool\_localpart HTTP/1.1

Responses:

**Status code 200:**

The username is available

Example

\{
  "available": true
\}

**Status code 400:**

Part of the request was invalid or the username is not available. This may include one of the following error codes:

* M\_USER\_IN\_USE : The desired username is already taken.
* M\_INVALID\_USERNAME : The desired username is not a valid user name.
* M\_EXCLUSIVE : The desired username is in the exclusive namespace claimed by an application service.

Example

\{
  "errcode": "M\_USER\_IN\_USE",
  "error": "Desired user ID is already taken."
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.6.9   Notes on password management](https://matrix.org/docs/spec/client_server/r0.6.1#id218)

Warning

Clients SHOULD enforce that the password provided is suitably complex. The password SHOULD include a lower-case letter, an upper-case letter, a number and a symbol and be at a minimum 8 characters in length. Servers MAY reject weak passwords with an error code M\_WEAK\_PASSWORD.

## [5.7   Adding Account Administrative Contact Information](https://matrix.org/docs/spec/client_server/r0.6.1#id219)

A homeserver may keep some contact information for administrative use. This is independent of any information kept by any identity servers, though can be proxied \(bound\) to the identity server in many cases.

Note

This section deals with two terms: "add" and "bind". Where "add" \(or "remove"\) is used, it is speaking about an identifier that was not bound to an identity server. As a result, "bind" \(or "unbind"\) references an identifier that is found in an identity server. Note that an identifer can be added and bound at the same time, depending on context.

### [5.7.1   GET /\_matrix/client/r0/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#id220)

Gets a list of the third party identifiers that the homeserver has associated with the user's account.

This is _not_ the same as the list of third party identifiers bound to the user's Matrix ID in identity servers.

Identifiers in this list may be used by the homeserver as, for example, identifiers that it will accept to reset the user's account password.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

No parameters

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| threepids | \[Third party identifier\] |   |

Third party identifier
| Parameter | Type | Description |
| --- | --- | --- |
| medium | enum | **Required.** The medium of the third party identifier. One of: \["email", "msisdn"\] |
| address | string | **Required.** The third party identifier address. |
| validated\_at | integer | **Required.** The timestamp, in milliseconds, when the identifier was validated by the identity server. |
| added\_at | integer | **Required.** The timestamp, in milliseconds, when the homeserver associated the third party identifier with the user. |

Example request:

GET /\_matrix/client/r0/account/3pid HTTP/1.1

Response:

**Status code 200:**

The lookup was successful.

Example

\{
  "threepids": \[
    \{
      "medium": "email",
      "address": "monkey\@banana.island",
      "validated\_at": 1535176800000,
      "added\_at": 1535336848756
    \}
  \]
\}

### [5.7.2   Deprecated: POST /\_matrix/client/r0/account/3pid](https://matrix.org/docs/spec/client_server/r0.6.1#id221)

Warning

This API is deprecated and will be removed from a future release.

Adds contact information to the user's account.

This endpoint is deprecated in favour of the more specific /3pid/add and /3pid/bind endpoints.

Note

Previously this endpoint supported a bind parameter. This parameter has been removed, making this endpoint behave as though it was false. This results in this endpoint being an equivalent to /3pid/bind rather than dual-purpose.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| three\_pid\_creds | ThreePidCredentials | **Required.** The third party credentials to associate with the account. |

ThreePidCredentials
| Parameter | Type | Description |
| --- | --- | --- |
| client\_secret | string | **Required.** The client secret used in the session with the identity server. |
| id\_server | string | **Required.** The identity server to use. |
| id\_access\_token | string | **Required.** An access token previously registered with the identity server. Servers can treat this as optional to distinguish between r0.5-compatible clients and this specification version. |
| sid | string | **Required.** The session identifier given by the identity server. |

Example request:

POST /\_matrix/client/r0/account/3pid HTTP/1.1
Content-Type: application/json

\{
  "three\_pid\_creds": \{
    "id\_server": "matrix.org",
    "id\_access\_token": "abc123\_OpaqueString",
    "sid": "abc123987",
    "client\_secret": "d0n'tT3ll"
  \}
\}

Responses:

**Status code 200:**

The addition was successful.

Example

\{
  "submit\_url": "https://example.org/path/to/submitToken"
\}

**Status code 403:**

The credentials could not be verified with the identity server.

Example

\{
  "errcode": "M\_THREEPID\_AUTH\_FAILED",
  "error": "The third party credentials could not be verified by the identity server."
\}

### [5.7.3   POST /\_matrix/client/r0/account/3pid/add](https://matrix.org/docs/spec/client_server/r0.6.1#id222)

This API endpoint uses the [User-Interactive Authentication API](https://matrix.org/docs/spec/client_server/r0.6.1#user-interactive-authentication-api).

Adds contact information to the user's account. Homeservers should use 3PIDs added through this endpoint for password resets instead of relying on the identity server.

Homeservers should prevent the caller from adding a 3PID to their account if it has already been added to another user's account on the homeserver.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| auth | Authentication Data | Additional authentication information for the user-interactive authentication API. |
| client\_secret | string | **Required.** The client secret used in the session with the homeserver. |
| sid | string | **Required.** The session identifier given by the homeserver. |

Authentication Data
| Parameter | Type | Description |
| --- | --- | --- |
| type | string | **Required.** The login type that the client is attempting to complete. |
| session | string | The value of the session key given by the homeserver. |

Example request:

POST /\_matrix/client/r0/account/3pid/add HTTP/1.1
Content-Type: application/json

\{
  "sid": "abc123987",
  "client\_secret": "d0n'tT3ll"
\}

Responses:

**Status code 200:**

The addition was successful.

Example

\{\}

**Status code 401:**

The homeserver requires additional authentication information.

Example

\{
  "flows": \[
    \{
      "stages": \[
        "example.type.foo"
      \]
    \}
  \],
  "params": \{
    "example.type.baz": \{
      "example\_key": "foobar"
    \}
  \},
  "session": "xxxxxxyz",
  "completed": \[
    "example.type.foo"
  \]
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.7.4   POST /\_matrix/client/r0/account/3pid/bind](https://matrix.org/docs/spec/client_server/r0.6.1#id223)

Binds a 3PID to the user's account through the specified identity server.

Homeservers should not prevent this request from succeeding if another user has bound the 3PID. Homeservers should simply proxy any errors received by the identity server to the caller.

Homeservers should track successful binds so they can be unbound later.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| client\_secret | string | **Required.** The client secret used in the session with the identity server. |
| id\_server | string | **Required.** The identity server to use. |
| id\_access\_token | string | **Required.** An access token previously registered with the identity server. |
| sid | string | **Required.** The session identifier given by the identity server. |

Example request:

POST /\_matrix/client/r0/account/3pid/bind HTTP/1.1
Content-Type: application/json

\{
  "id\_server": "example.org",
  "id\_access\_token": "abc123\_OpaqueString",
  "sid": "abc123987",
  "client\_secret": "d0n'tT3ll"
\}

Responses:

**Status code 200:**

The addition was successful.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.7.5   POST /\_matrix/client/r0/account/3pid/delete](https://matrix.org/docs/spec/client_server/r0.6.1#id224)

Removes a third party identifier from the user's account. This might not cause an unbind of the identifier from the identity server.

Unlike other endpoints, this endpoint does not take an id\_access\_token parameter because the homeserver is expected to sign the request to the identity server instead.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| id\_server | string | The identity server to unbind from. If not provided, the homeserver MUST use the id\_server the identifier was added through. If the homeserver does not know the original id\_server, it MUST return a id\_server\_unbind\_result of no-support. |
| medium | enum | **Required.** The medium of the third party identifier being removed. One of: \["email", "msisdn"\] |
| address | string | **Required.** The third party address being removed. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| id\_server\_unbind\_result | enum | **Required.** An indicator as to whether or not the homeserver was able to unbind the 3PID from the identity server. success indicates that the indentity server has unbound the identifier whereas no-support indicates that the identity server refuses to support the request or the homeserver was not able to determine an identity server to unbind from. One of: \["no-support", "success"\] |

Example request:

POST /\_matrix/client/r0/account/3pid/delete HTTP/1.1
Content-Type: application/json

\{
  "id\_server": "example.org",
  "medium": "email",
  "address": "example\@example.org"
\}

Response:

**Status code 200:**

The homeserver has disassociated the third party identifier from the user.

Example

\{
  "id\_server\_unbind\_result": "success"
\}

### [5.7.6   POST /\_matrix/client/r0/account/3pid/unbind](https://matrix.org/docs/spec/client_server/r0.6.1#id225)

Removes a user's third party identifier from the provided identity server without removing it from the homeserver.

Unlike other endpoints, this endpoint does not take an id\_access\_token parameter because the homeserver is expected to sign the request to the identity server instead.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| id\_server | string | The identity server to unbind from. If not provided, the homeserver MUST use the id\_server the identifier was added through. If the homeserver does not know the original id\_server, it MUST return a id\_server\_unbind\_result of no-support. |
| medium | enum | **Required.** The medium of the third party identifier being removed. One of: \["email", "msisdn"\] |
| address | string | **Required.** The third party address being removed. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| id\_server\_unbind\_result | enum | **Required.** An indicator as to whether or not the identity server was able to unbind the 3PID. success indicates that the identity server has unbound the identifier whereas no-support indicates that the identity server refuses to support the request or the homeserver was not able to determine an identity server to unbind from. One of: \["no-support", "success"\] |

Example request:

POST /\_matrix/client/r0/account/3pid/unbind HTTP/1.1
Content-Type: application/json

\{
  "id\_server": "example.org",
  "medium": "email",
  "address": "example\@example.org"
\}

Response:

**Status code 200:**

The identity server has disassociated the third party identifier from the user.

Example

\{
  "id\_server\_unbind\_result": "success"
\}

### [5.7.7   POST /\_matrix/client/r0/account/3pid/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#id226)

The homeserver must check that the given email address is **not** already associated with an account on this homeserver. This API should be used to request validation tokens when adding an email address to an account. This API's parameters and response are identical to that of the [/register/email/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-register-email-requesttoken) endpoint. The homeserver should validate the email itself, either by sending a validation email itself or by using a service it has control over.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| client\_secret | string | **Required.** A unique string generated by the client, and used to identify the validation attempt. It must be a string consisting of the characters \[0-9a-zA-Z.=\_-\]. Its length must not exceed 255 characters and it must not be empty. |
| email | string | **Required.** The email address to validate. |
| send\_attempt | integer | **Required.** The server will only send an email if the send\_attempt is a number greater than the most recent one which it has seen, scoped to that email + client\_secret pair. This is to avoid repeatedly sending the same email in the case of request retries between the POSTing user and the identity server. The client should increment this value if they desire a new email \(e.g. a reminder\) to be sent. If they do not, the server should respond with success but not resend the email. |
| next\_link | string | Optional. When the validation is completed, the identity server will redirect the user to this URL. This option is ignored when submitting 3PID validation information through a POST request. |
| id\_server | string | 
The hostname of the identity server to communicate with. May optionally include a port. This parameter is ignored when the homeserver handles 3PID verification.

This parameter is deprecated with a plan to be removed in a future specification version for /account/password and /register requests.

 |
| id\_access\_token | string | 

An access token previously registered with the identity server. Servers can treat this as optional to distinguish between r0.5-compatible clients and this specification version.

Required if an id\_server is supplied.

 |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| sid | string | **Required.** The session ID. Session IDs are opaque strings that must consist entirely of the characters \[0-9a-zA-Z.=\_-\]. Their length must not exceed 255 characters and they must not be empty. |
| submit\_url | string | 
An optional field containing a URL where the client must submit the validation token to, with identical parameters to the Identity Service API's POST /validate/email/submitToken endpoint \(without the requirement for an access token\). The homeserver must send this token to the user \(if applicable\), who should then be prompted to provide it to the client.

If this field is not present, the client can assume that verification will happen without the client's involvement provided the homeserver advertises this specification version in the /versions response \(ie: r0.5.0\).

 |

Example request:

POST /\_matrix/client/r0/account/3pid/email/requestToken HTTP/1.1
Content-Type: application/json

\{
  "client\_secret": "monkeys\_are\_GREAT",
  "email": "alice\@example.org",
  "send\_attempt": 1,
  "next\_link": "https://example.org/congratulations.html",
  "id\_server": "id.example.com",
  "id\_access\_token": "string"
\}

Responses:

**Status code 200:**

An email was sent to the given address. Note that this may be an email containing the validation token or it may be informing the user of an error.

Example

\{
  "sid": "123abc",
  "submit\_url": "https://example.org/path/to/submitToken"
\}

**Status code 400:**

The third party identifier is already in use on the homeserver, or the request was invalid. The error code M\_SERVER\_NOT\_TRUSTED can be returned if the server does not trust/support the identity server provided in the request.

Example

\{
  "errcode": "M\_THREEPID\_IN\_USE",
  "error": "Third party identifier already in use"
\}

**Status code 403:**

The homeserver does not allow the third party identifier as a contact option.

Example

\{
  "errcode": "M\_THREEPID\_DENIED",
  "error": "Third party identifier is not allowed"
\}

### [5.7.8   POST /\_matrix/client/r0/account/3pid/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#id227)

The homeserver must check that the given phone number is **not** already associated with an account on this homeserver. This API should be used to request validation tokens when adding a phone number to an account. This API's parameters and response are identical to that of the [/register/msisdn/requestToken](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-register-email-requesttoken) endpoint. The homeserver should validate the phone number itself, either by sending a validation message itself or by using a service it has control over.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| client\_secret | string | **Required.** A unique string generated by the client, and used to identify the validation attempt. It must be a string consisting of the characters \[0-9a-zA-Z.=\_-\]. Its length must not exceed 255 characters and it must not be empty. |
| country | string | **Required.** The two-letter uppercase ISO-3166-1 alpha-2 country code that the number in phone\_number should be parsed as if it were dialled from. |
| phone\_number | string | **Required.** The phone number to validate. |
| send\_attempt | integer | **Required.** The server will only send an SMS if the send\_attempt is a number greater than the most recent one which it has seen, scoped to that country + phone\_number + client\_secret triple. This is to avoid repeatedly sending the same SMS in the case of request retries between the POSTing user and the identity server. The client should increment this value if they desire a new SMS \(e.g. a reminder\) to be sent. |
| next\_link | string | Optional. When the validation is completed, the identity server will redirect the user to this URL. This option is ignored when submitting 3PID validation information through a POST request. |
| id\_server | string | 
The hostname of the identity server to communicate with. May optionally include a port. This parameter is ignored when the homeserver handles 3PID verification.

This parameter is deprecated with a plan to be removed in a future specification version for /account/password and /register requests.

 |
| id\_access\_token | string | 

An access token previously registered with the identity server. Servers can treat this as optional to distinguish between r0.5-compatible clients and this specification version.

Required if an id\_server is supplied.

 |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| sid | string | **Required.** The session ID. Session IDs are opaque strings that must consist entirely of the characters \[0-9a-zA-Z.=\_-\]. Their length must not exceed 255 characters and they must not be empty. |
| submit\_url | string | 
An optional field containing a URL where the client must submit the validation token to, with identical parameters to the Identity Service API's POST /validate/email/submitToken endpoint \(without the requirement for an access token\). The homeserver must send this token to the user \(if applicable\), who should then be prompted to provide it to the client.

If this field is not present, the client can assume that verification will happen without the client's involvement provided the homeserver advertises this specification version in the /versions response \(ie: r0.5.0\).

 |

Example request:

POST /\_matrix/client/r0/account/3pid/msisdn/requestToken HTTP/1.1
Content-Type: application/json

\{
  "client\_secret": "monkeys\_are\_GREAT",
  "country": "GB",
  "phone\_number": "07700900001",
  "send\_attempt": 1,
  "next\_link": "https://example.org/congratulations.html",
  "id\_server": "id.example.com",
  "id\_access\_token": "string"
\}

Responses:

**Status code 200:**

An SMS message was sent to the given phone number.

Example

\{
  "sid": "123abc",
  "submit\_url": "https://example.org/path/to/submitToken"
\}

**Status code 400:**

The third party identifier is already in use on the homeserver, or the request was invalid. The error code M\_SERVER\_NOT\_TRUSTED can be returned if the server does not trust/support the identity server provided in the request.

Example

\{
  "errcode": "M\_THREEPID\_IN\_USE",
  "error": "Third party identifier already in use"
\}

**Status code 403:**

The homeserver does not allow the third party identifier as a contact option.

Example

\{
  "errcode": "M\_THREEPID\_DENIED",
  "error": "Third party identifier is not allowed"
\}

## [5.8   Current account information](https://matrix.org/docs/spec/client_server/r0.6.1#id228)

### [5.8.1   GET /\_matrix/client/r0/account/whoami](https://matrix.org/docs/spec/client_server/r0.6.1#id229)

Gets information about the owner of a given access token.

Note that, as with the rest of the Client-Server API, Application Services may masquerade as users within their namespace by giving a user\_id query parameter. In this situation, the server should verify that the given user\_id is registered by the appservice, and return it in the response body.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

No parameters

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| user\_id | string | **Required.** The user id that owns the access token. |

Example request:

GET /\_matrix/client/r0/account/whoami HTTP/1.1

Responses:

**Status code 200:**

The token belongs to a known user.

Example

\{
  "user\_id": "\@joe:example.org"
\}

**Status code 401:**

The token is not recognised

Example

\{
  "errcode": "M\_UNKNOWN\_TOKEN",
  "error": "Unrecognised access token."
\}

**Status code 403:**

The appservice cannot masquerade as the user or has not registered them.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "Application service has not registered this user."
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [5.8.2   Notes on identity servers](https://matrix.org/docs/spec/client_server/r0.6.1#id230)

Identity servers in Matrix store bindings \(relationships\) between a user's third party identifier, typically email or phone number, and their user ID. Once a user has chosen an identity server, that identity server should be used by all clients.

Clients can see which identity server the user has chosen through the m.identity\_server account data event, as described below. Clients SHOULD refrain from making requests to any identity server until the presence of m.identity\_server is confirmed as \(not\) present. If present, the client SHOULD check for the presence of the base\_url property in the event's content. If the base\_url is present, the client SHOULD use the identity server in that property as the identity server for the user. If the base\_url is missing, or the account data event is not present, the client SHOULD use whichever default value it normally would for an identity server, if applicable. Clients SHOULD NOT update the account data with the default identity server when the user is missing an identity server in their account data.

Clients SHOULD listen for changes to the m.identity\_server account data event and update the identity server they are contacting as a result.

If the client offers a way to set the identity server to use, it MUST update the value of m.identity\_server accordingly. A base\_url of null MUST be treated as though the user does not want to use an identity server, disabling all related functionality as a result.

Clients SHOULD refrain from populating the account data as a migration step for users who are lacking the account data, unless the user sets the identity server within the client to a value. For example, a user which has no m.identity\_server account data event should not end up with the client's default identity server in their account data, unless the user first visits their account settings to set the identity server.

#### [5.8.2.1   m.identity\_server](https://matrix.org/docs/spec/client_server/r0.6.1#id231)

Persists the user's preferred identity server, or preference to not use an identity server at all, in the user's account data.

| Content Key | Type | Description |
| --- | --- | --- |
| base\_url | string | The URL of the identity server the user prefers to use, or null if the user does not want to use an identity server. This value is similar in structure to the base\_url for identity servers in the .well-known/matrix/client schema. |

Example:

\{
    "content": \{
        "base\_url": "https://example.org"
    \},
    "type": "m.identity\_server"
\}

# [6   Capabilities negotiation](https://matrix.org/docs/spec/client_server/r0.6.1#id232)

A homeserver may not support certain operations and clients must be able to query for what the homeserver can and can't offer. For example, a homeserver may not support users changing their password as it is configured to perform authentication against an external system.

The capabilities advertised through this system are intended to advertise functionality which is optional in the API, or which depend in some way on the state of the user or server. This system should not be used to advertise unstable or experimental features \- this is better done by the /versions endpoint.

Some examples of what a reasonable capability could be are:

* Whether the server supports user presence.
* Whether the server supports optional features, such as the user or room directories.
* The rate limits or file type restrictions imposed on clients by the server.

Some examples of what should **not** be a capability are:

* Whether the server supports a feature in the unstable specification.
* Media size limits - these are handled by the /media/r0/config API.
* Optional encodings or alternative transports for communicating with the server.

Capabilities prefixed with m. are reserved for definition in the Matrix specification while other values may be used by servers using the Java package naming convention. The capabilities supported by the Matrix specification are defined later in this section.

## [6.1   GET /\_matrix/client/r0/capabilities](https://matrix.org/docs/spec/client_server/r0.6.1#id233)

Gets information about the server's supported feature set and other relevant capabilities.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

No parameters

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| capabilities | Capabilities | **Required.** The custom capabilities the server supports, using the Java package naming convention. |

Capabilities
| Parameter | Type | Description |
| --- | --- | --- |
| m.change\_password | ChangePasswordCapability | Capability to indicate if the user can change their password. |
| m.room\_versions | RoomVersionsCapability | The room versions the server supports. |

ChangePasswordCapability
| Parameter | Type | Description |
| --- | --- | --- |
| enabled | boolean | **Required.** True if the user can change their password, false otherwise. |

RoomVersionsCapability
| Parameter | Type | Description |
| --- | --- | --- |
| default | string | **Required.** The default room version the server is using for new rooms. |
| available | AvailableRoomVersions | **Required.** A detailed description of the room versions the server supports. |

RoomVersionStability
| Parameter | Type | Description |
| --- | --- | --- |
| \(mapped value\) | enum | The stability of the room version. One of: \["stable", "unstable"\] |

Example request:

GET /\_matrix/client/r0/capabilities HTTP/1.1

Responses:

**Status code 200:**

The capabilities of the server.

Example

\{
  "capabilities": \{
    "m.change\_password": \{
      "enabled": false
    \},
    "m.room\_versions": \{
      "default": "1",
      "available": \{
        "1": "stable",
        "2": "stable",
        "3": "unstable",
        "test-version": "unstable"
      \}
    \},
    "com.example.custom.ratelimit": \{
      "max\_requests\_per\_hour": 600
    \}
  \}
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

## [6.2   m.change\_password capability](https://matrix.org/docs/spec/client_server/r0.6.1#id234)

This capability has a single flag, enabled, which indicates whether or not the user can use the /account/password API to change their password. If not present, the client should assume that password changes are possible via the API. When present, clients SHOULD respect the capability's enabled flag and indicate to the user if they are unable to change their password.

An example of the capability API's response for this capability is:

\{
  "capabilities": \{
    "m.change\_password": \{
      "enabled": false
    \}
  \}
\}

## [6.3   m.room\_versions capability](https://matrix.org/docs/spec/client_server/r0.6.1#id235)

This capability describes the default and available room versions a server supports, and at what level of stability. Clients should make use of this capability to determine if users need to be encouraged to upgrade their rooms.

An example of the capability API's response for this capability is:

\{
  "capabilities": \{
    "m.room\_versions": \{
      "default": "1",
      "available": \{
        "1": "stable",
        "2": "stable",
        "3": "unstable",
        "custom-version": "unstable"
      \}
    \}
  \}
\}

This capability mirrors the same restrictions of [room versions](https://matrix.org/docs/spec/index.html#room-versions) to describe which versions are stable and unstable. Clients should assume that the default version is stable. Any version not explicitly labelled as stable in the available versions is to be treated as unstable. For example, a version listed as future-stable should be treated as unstable.

The default version is the version the server is using to create new rooms. Clients should encourage users with sufficient permissions in a room to upgrade their room to the default version when the room is using an unstable version.

When this capability is not listed, clients should use "1" as the default and only stable available room version.

# [7   Pagination](https://matrix.org/docs/spec/client_server/r0.6.1#id236)

Note

The paths referred to in this section are not actual endpoints. They only serve as examples to explain how pagination functions.

Pagination is the process of dividing a dataset into multiple discrete pages. Matrix makes use of pagination to allow clients to view extremely large datasets. These datasets are not limited to events in a room \(for example clients may want to paginate a list of rooms in addition to events within those rooms\). Regardless of what is being paginated, there is a common approach which is used to give clients an easy way of selecting subsets of a potentially changing dataset. Each endpoint that uses pagination may use different parameters. However the theme among them is that they take a from and to token, and occasionally a limit and dir. Together, these parameters describe the position in a data set, where from and to are known as "stream tokens" matching the regular expression \[a-zA-Z0-9.=\_-\]+. If supported, the dir defines the direction of events to return: either forwards \(f\) or backwards \(b\). The response may contain tokens that can be used for retrieving results before or after the returned set. These tokens may be called start or prev\_batch for retrieving the previous result set, or end, next\_batch or next\_token for retrieving the next result set.

In the following examples, 'START' and 'END' are placeholders to signify the start and end of the data sets respectively.

For example, if an endpoint had events E1 \-> E15. The client wants the last 5 events and doesn't know any previous events:

S                                                    E
|-E1-E2-E3-E4-E5-E6-E7-E8-E9-E10-E11-E12-E13-E14-E15-|
|                               |                    |
|                          \_\_\_\_\_|  \<--backwards--    |
|\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_       |         |        \_\_\_\_\_\_\_\_|
                   |      |         |        |
 GET /somepath\?to=START\&limit=5\&dir=b\&from=END
 Returns:
   E15,E14,E13,E12,E11

Another example: a public room list has rooms R1 \-> R17. The client is showing 5 rooms at a time on screen, and is on page 2. They want to now show page 3 \(rooms R11 \-> 15\):

S                                                           E
|  0  1  2  3  4  5  6  7  8  9  10  11  12  13  14  15  16 | stream token
|-R1-R2-R3-R4-R5-R6-R7-R8-R9-R10-R11-R12-R13-R14-R15-R16-R17| room
                  |\_\_\_\_\_\_\_\_\_\_\_\_| |\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_|
                        |                |
                    Currently            |
                    viewing              |
                                         |
                         GET /roomslist\?from=9\&to=END\&limit=5
                         Returns: R11,R12,R13,R14,R15

Note that tokens are treated in an _exclusive_, not inclusive, manner. The end token from the initial request was '9' which corresponded to R10. When the 2nd request was made, R10 did not appear again, even though from=9 was specified. If you know the token, you already have the data.

Responses for pagination-capable endpoints SHOULD have a chunk array alongside the applicable stream tokens to represent the result set.

In general, when the end of a result set is reached the applicable stream token will be excluded from the response. For example, if a user was backwards-paginating events in a room they'd eventually reach the first event in the room. In this scenario, the prev\_batch token would be excluded from the response. Some paginated endpoints are open-ended in one direction, such as endpoints which expose an event stream for an active room. In this case, it is not possible for the client to reach the true "end" of the data set and therefore should always be presented with a token to keep moving forwards.

# [8   Filtering](https://matrix.org/docs/spec/client_server/r0.6.1#id237)

Filters can be created on the server and can be passed as a parameter to APIs which return events. These filters alter the data returned from those APIs. Not all APIs accept filters.

## [8.1   Lazy-loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#id238)

Membership events often take significant resources for clients to track. In an effort to reduce the number of resources used, clients can enable "lazy-loading" for room members. By doing this, servers will attempt to only send membership events which are relevant to the client.

It is important to understand that lazy-loading is not intended to be a perfect optimisation, and that it may not be practical for the server to calculate precisely which membership events are relevant to the client. As a result, it is valid for the server to send redundant membership events to the client to ease implementation, although such redundancy should be minimised where possible to conserve bandwidth.

In terms of filters, lazy-loading is enabled by enabling lazy\_load\_members on a RoomEventFilter \(or a StateFilter in the case of /sync only\). When enabled, lazy-loading aware endpoints \(see below\) will only include membership events for the sender of events being included in the response. For example, if a client makes a /sync request with lazy-loading enabled, the server will only return membership events for the sender of events in the timeline, not all members of a room.

When processing a sequence of events \(e.g. by looping on /sync or paginating /messages\), it is common for blocks of events in the sequence to share a similar set of senders. Rather than responses in the sequence sending duplicate membership events for these senders to the client, the server MAY assume that clients will remember membership events they have already been sent, and choose to skip sending membership events for members whose membership has not changed. These are called 'redundant membership events'. Clients may request that redundant membership events are always included in responses by setting include\_redundant\_members to true in the filter.

The expected pattern for using lazy-loading is currently:

* Client performs an initial /sync with lazy-loading enabled, and receives only the membership events which relate to the senders of the events it receives.
* Clients which support display-name tab-completion or other operations which require rapid access to all members in a room should call /members for the currently selected room, with an \?at parameter set to the /sync response's from token. The member list for the room is then maintained by the state in subsequent incremental /sync responses.
* Clients which do not support tab-completion may instead pull in profiles for arbitrary users \(e.g. read receipts, typing notifications\) on demand by querying the room state or /profile.

<!-- TODO-spec
This implies that GET /state should also take an ``?at`` param -->

The current endpoints which support lazy-loading room members are:

* [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync)
* [/rooms/\<room\_id>/messages](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-messages)
* [/rooms/\{roomId\}/context/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-context-eventid)

## [8.2   API endpoints](https://matrix.org/docs/spec/client_server/r0.6.1#id239)

### [8.2.1   POST /\_matrix/client/r0/user/\{userId\}/filter](https://matrix.org/docs/spec/client_server/r0.6.1#id240)

Uploads a new filter definition to the homeserver. Returns a filter ID that may be used in future requests to restrict which events are returned to the client.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The id of the user uploading the filter. The access token must be authorized to make requests for this user id. |
| _JSON body parameters_ |
| event\_fields | \[string\] | List of event fields to include. If this list is absent then all fields are included. The entries may include '.' characters to indicate sub-fields. So \['content.body'\] will include the 'body' field of the 'content' object. A literal '.' character in a field name may be escaped using a '\\'. A server may include more fields than were requested. |
| event\_format | enum | The format to use for events. 'client' will return the events in a format suitable for clients. 'federation' will return the raw event as received over federation. The default is 'client'. One of: \["client", "federation"\] |
| presence | EventFilter | The presence updates to include. |
| account\_data | EventFilter | The user account data that isn't associated with rooms to include. |
| room | RoomFilter | Filters to be applied to room data. |

EventFilter
| Parameter | Type | Description |
| --- | --- | --- |
| limit | integer | The maximum number of events to return. |
| not\_senders | \[string\] | A list of sender IDs to exclude. If this list is absent then no senders are excluded. A matching sender will be excluded even if it is listed in the 'senders' filter. |
| not\_types | \[string\] | A list of event types to exclude. If this list is absent then no event types are excluded. A matching type will be excluded even if it is listed in the 'types' filter. A '\*' can be used as a wildcard to match any sequence of characters. |
| senders | \[string\] | A list of senders IDs to include. If this list is absent then all senders are included. |
| types | \[string\] | A list of event types to include. If this list is absent then all event types are included. A '\*' can be used as a wildcard to match any sequence of characters. |

RoomFilter
| Parameter | Type | Description |
| --- | --- | --- |
| not\_rooms | \[string\] | A list of room IDs to exclude. If this list is absent then no rooms are excluded. A matching room will be excluded even if it is listed in the 'rooms' filter. This filter is applied before the filters in ephemeral, state, timeline or account\_data |
| rooms | \[string\] | A list of room IDs to include. If this list is absent then all rooms are included. This filter is applied before the filters in ephemeral, state, timeline or account\_data |
| ephemeral | RoomEventFilter | The events that aren't recorded in the room history, e.g. typing and receipts, to include for rooms. |
| include\_leave | boolean | Include rooms that the user has left in the sync, default false |
| state | StateFilter | The state events to include for rooms. |
| timeline | RoomEventFilter | The message and state update events to include for rooms. |
| account\_data | RoomEventFilter | The per user account data to include for rooms. |

StateFilter
| Parameter | Type | Description |
| --- | --- | --- |
| limit | integer | The maximum number of events to return. |
| not\_senders | \[string\] | A list of sender IDs to exclude. If this list is absent then no senders are excluded. A matching sender will be excluded even if it is listed in the 'senders' filter. |
| not\_types | \[string\] | A list of event types to exclude. If this list is absent then no event types are excluded. A matching type will be excluded even if it is listed in the 'types' filter. A '\*' can be used as a wildcard to match any sequence of characters. |
| senders | \[string\] | A list of senders IDs to include. If this list is absent then all senders are included. |
| types | \[string\] | A list of event types to include. If this list is absent then all event types are included. A '\*' can be used as a wildcard to match any sequence of characters. |
| lazy\_load\_members | boolean | If true, enables lazy-loading of membership events. See [Lazy-loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| include\_redundant\_members | boolean | If true, sends all membership events for all events, even if they have already been sent to the client. Does not apply unless lazy\_load\_members is true. See [Lazy- loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| not\_rooms | \[string\] | A list of room IDs to exclude. If this list is absent then no rooms are excluded. A matching room will be excluded even if it is listed in the 'rooms' filter. |
| rooms | \[string\] | A list of room IDs to include. If this list is absent then all rooms are included. |
| contains\_url | boolean | If true, includes only events with a url key in their content. If false, excludes those events. If omitted, url key is not considered for filtering. |

RoomEventFilter
| Parameter | Type | Description |
| --- | --- | --- |
| limit | integer | The maximum number of events to return. |
| not\_senders | \[string\] | A list of sender IDs to exclude. If this list is absent then no senders are excluded. A matching sender will be excluded even if it is listed in the 'senders' filter. |
| not\_types | \[string\] | A list of event types to exclude. If this list is absent then no event types are excluded. A matching type will be excluded even if it is listed in the 'types' filter. A '\*' can be used as a wildcard to match any sequence of characters. |
| senders | \[string\] | A list of senders IDs to include. If this list is absent then all senders are included. |
| types | \[string\] | A list of event types to include. If this list is absent then all event types are included. A '\*' can be used as a wildcard to match any sequence of characters. |
| lazy\_load\_members | boolean | If true, enables lazy-loading of membership events. See [Lazy-loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| include\_redundant\_members | boolean | If true, sends all membership events for all events, even if they have already been sent to the client. Does not apply unless lazy\_load\_members is true. See [Lazy- loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| not\_rooms | \[string\] | A list of room IDs to exclude. If this list is absent then no rooms are excluded. A matching room will be excluded even if it is listed in the 'rooms' filter. |
| rooms | \[string\] | A list of room IDs to include. If this list is absent then all rooms are included. |
| contains\_url | boolean | If true, includes only events with a url key in their content. If false, excludes those events. If omitted, url key is not considered for filtering. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| filter\_id | string | **Required.** The ID of the filter that was created. Cannot start with a \{ as this character is used to determine if the filter provided is inline JSON or a previously declared filter by homeservers on some APIs. |

Example request:

POST /\_matrix/client/r0/user/\%40alice\%3Aexample.com/filter HTTP/1.1
Content-Type: application/json

\{
  "room": \{
    "state": \{
      "types": \[
        "m.room.\*"
      \],
      "not\_rooms": \[
        "\!726s6s6q:example.com"
      \]
    \},
    "timeline": \{
      "limit": 10,
      "types": \[
        "m.room.message"
      \],
      "not\_rooms": \[
        "\!726s6s6q:example.com"
      \],
      "not\_senders": \[
        "\@spam:example.com"
      \]
    \},
    "ephemeral": \{
      "types": \[
        "m.receipt",
        "m.typing"
      \],
      "not\_rooms": \[
        "\!726s6s6q:example.com"
      \],
      "not\_senders": \[
        "\@spam:example.com"
      \]
    \}
  \},
  "presence": \{
    "types": \[
      "m.presence"
    \],
    "not\_senders": \[
      "\@alice:example.com"
    \]
  \},
  "event\_format": "client",
  "event\_fields": \[
    "type",
    "content",
    "sender"
  \]
\}

Response:

**Status code 200:**

The filter was created.

Example

\{
  "filter\_id": "66696p746572"
\}

### [8.2.2   GET /\_matrix/client/r0/user/\{userId\}/filter/\{filterId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id241)

Download a filter

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user ID to download a filter for. |
| filterId | string | **Required.** The filter ID to download. |

Response format:

Filter
| Parameter | Type | Description |
| --- | --- | --- |
| event\_fields | \[string\] | List of event fields to include. If this list is absent then all fields are included. The entries may include '.' characters to indicate sub-fields. So \['content.body'\] will include the 'body' field of the 'content' object. A literal '.' character in a field name may be escaped using a '\\'. A server may include more fields than were requested. |
| event\_format | enum | The format to use for events. 'client' will return the events in a format suitable for clients. 'federation' will return the raw event as received over federation. The default is 'client'. One of: \["client", "federation"\] |
| presence | EventFilter | The presence updates to include. |
| account\_data | EventFilter | The user account data that isn't associated with rooms to include. |
| room | RoomFilter | Filters to be applied to room data. |

EventFilter
| Parameter | Type | Description |
| --- | --- | --- |
| limit | integer | The maximum number of events to return. |
| not\_senders | \[string\] | A list of sender IDs to exclude. If this list is absent then no senders are excluded. A matching sender will be excluded even if it is listed in the 'senders' filter. |
| not\_types | \[string\] | A list of event types to exclude. If this list is absent then no event types are excluded. A matching type will be excluded even if it is listed in the 'types' filter. A '\*' can be used as a wildcard to match any sequence of characters. |
| senders | \[string\] | A list of senders IDs to include. If this list is absent then all senders are included. |
| types | \[string\] | A list of event types to include. If this list is absent then all event types are included. A '\*' can be used as a wildcard to match any sequence of characters. |

RoomFilter
| Parameter | Type | Description |
| --- | --- | --- |
| not\_rooms | \[string\] | A list of room IDs to exclude. If this list is absent then no rooms are excluded. A matching room will be excluded even if it is listed in the 'rooms' filter. This filter is applied before the filters in ephemeral, state, timeline or account\_data |
| rooms | \[string\] | A list of room IDs to include. If this list is absent then all rooms are included. This filter is applied before the filters in ephemeral, state, timeline or account\_data |
| ephemeral | RoomEventFilter | The events that aren't recorded in the room history, e.g. typing and receipts, to include for rooms. |
| include\_leave | boolean | Include rooms that the user has left in the sync, default false |
| state | StateFilter | The state events to include for rooms. |
| timeline | RoomEventFilter | The message and state update events to include for rooms. |
| account\_data | RoomEventFilter | The per user account data to include for rooms. |

StateFilter
| Parameter | Type | Description |
| --- | --- | --- |
| limit | integer | The maximum number of events to return. |
| not\_senders | \[string\] | A list of sender IDs to exclude. If this list is absent then no senders are excluded. A matching sender will be excluded even if it is listed in the 'senders' filter. |
| not\_types | \[string\] | A list of event types to exclude. If this list is absent then no event types are excluded. A matching type will be excluded even if it is listed in the 'types' filter. A '\*' can be used as a wildcard to match any sequence of characters. |
| senders | \[string\] | A list of senders IDs to include. If this list is absent then all senders are included. |
| types | \[string\] | A list of event types to include. If this list is absent then all event types are included. A '\*' can be used as a wildcard to match any sequence of characters. |
| lazy\_load\_members | boolean | If true, enables lazy-loading of membership events. See [Lazy-loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| include\_redundant\_members | boolean | If true, sends all membership events for all events, even if they have already been sent to the client. Does not apply unless lazy\_load\_members is true. See [Lazy- loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| not\_rooms | \[string\] | A list of room IDs to exclude. If this list is absent then no rooms are excluded. A matching room will be excluded even if it is listed in the 'rooms' filter. |
| rooms | \[string\] | A list of room IDs to include. If this list is absent then all rooms are included. |
| contains\_url | boolean | If true, includes only events with a url key in their content. If false, excludes those events. If omitted, url key is not considered for filtering. |

RoomEventFilter
| Parameter | Type | Description |
| --- | --- | --- |
| limit | integer | The maximum number of events to return. |
| not\_senders | \[string\] | A list of sender IDs to exclude. If this list is absent then no senders are excluded. A matching sender will be excluded even if it is listed in the 'senders' filter. |
| not\_types | \[string\] | A list of event types to exclude. If this list is absent then no event types are excluded. A matching type will be excluded even if it is listed in the 'types' filter. A '\*' can be used as a wildcard to match any sequence of characters. |
| senders | \[string\] | A list of senders IDs to include. If this list is absent then all senders are included. |
| types | \[string\] | A list of event types to include. If this list is absent then all event types are included. A '\*' can be used as a wildcard to match any sequence of characters. |
| lazy\_load\_members | boolean | If true, enables lazy-loading of membership events. See [Lazy-loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| include\_redundant\_members | boolean | If true, sends all membership events for all events, even if they have already been sent to the client. Does not apply unless lazy\_load\_members is true. See [Lazy- loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information. Defaults to false. |
| not\_rooms | \[string\] | A list of room IDs to exclude. If this list is absent then no rooms are excluded. A matching room will be excluded even if it is listed in the 'rooms' filter. |
| rooms | \[string\] | A list of room IDs to include. If this list is absent then all rooms are included. |
| contains\_url | boolean | If true, includes only events with a url key in their content. If false, excludes those events. If omitted, url key is not considered for filtering. |

Example request:

GET /\_matrix/client/r0/user/\%40alice\%3Aexample.com/filter/66696p746572 HTTP/1.1

Responses:

**Status code 200:**

"The filter defintion"

Example

\{
  "room": \{
    "state": \{
      "types": \[
        "m.room.\*"
      \],
      "not\_rooms": \[
        "\!726s6s6q:example.com"
      \]
    \},
    "timeline": \{
      "limit": 10,
      "types": \[
        "m.room.message"
      \],
      "not\_rooms": \[
        "\!726s6s6q:example.com"
      \],
      "not\_senders": \[
        "\@spam:example.com"
      \]
    \},
    "ephemeral": \{
      "types": \[
        "m.receipt",
        "m.typing"
      \],
      "not\_rooms": \[
        "\!726s6s6q:example.com"
      \],
      "not\_senders": \[
        "\@spam:example.com"
      \]
    \}
  \},
  "presence": \{
    "types": \[
      "m.presence"
    \],
    "not\_senders": \[
      "\@alice:example.com"
    \]
  \},
  "event\_format": "client",
  "event\_fields": \[
    "type",
    "content",
    "sender"
  \]
\}

**Status code 404:**

Unknown filter.

# [9   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id242)

The model of conversation history exposed by the client-server API can be considered as a list of events. The server 'linearises' the eventually-consistent event graph of events into an 'event stream' at any given point in time:

\[E0\]->\[E1\]->\[E2\]->\[E3\]->\[E4\]->\[E5\]

Warning

The format of events can change depending on room version. Check the [room version specification](https://matrix.org/docs/spec/index.html#room-versions) for specific details on what to expect for event formats. Examples contained within the client-server specification are expected to be compatible with all specified room versions, however some differences may still apply.

For this version of the specification, clients only need to worry about the event ID format being different depending on room version. Clients should not be parsing the event ID, and instead be treating it as an opaque string. No changes should be required to support the currently available room versions.

## [9.1   Types of room events](https://matrix.org/docs/spec/client_server/r0.6.1#id243)

Room events are split into two categories:

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">State Events:</th><td class="field-body">These are events which update the metadata state of the room (e.g. room topic, room membership etc). State is keyed by a tuple of event <tt class="docutils literal">type</tt> and a <tt class="docutils literal">state_key</tt>. State in the room with the same key-tuple will be overwritten.</td></tr><tr class="field"><th class="field-name">Message events:</th><td class="field-body">These are events which describe transient "once-off" activity in a room: typically communication such as sending an instant message or setting up a VoIP call.</td></tr></tbody></table>

This specification outlines several events, all with the event type prefix m.. \(See [Room Events](https://matrix.org/docs/spec/client_server/r0.6.1#room-events) for the m. event specification.\) However, applications may wish to add their own type of event, and this can be achieved using the REST API detailed in the following sections. If new events are added, the event type key SHOULD follow the Java package naming convention, e.g. com.example.myapp.event. This ensures event types are suitably namespaced for each application and reduces the risk of clashes.

Note

Events are not limited to the types defined in this specification. New or custom event types can be created on a whim using the Java package naming convention. For example, a com.example.game.score event can be sent by clients and other clients would receive it through Matrix, assuming the client has access to the com.example namespace.

Note that the structure of these events may be different than those in the server-server API.

### [9.1.1   Event Fields](https://matrix.org/docs/spec/client_server/r0.6.1#id244)

The basic set of fields all events must have.

Event
| Key | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |

### [9.1.2   Room Event Fields](https://matrix.org/docs/spec/client_server/r0.6.1#id245)

Room Events have the following fields.

Room Event
| Key | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |

UnsignedData
| Key | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

<!-- This is normally where we'd put the common_state_event_fields variable for the --><!-- magic table of what makes up a state event, however the table is verbose in our --><!-- custom rendering of swagger. To combat this, we just hardcode this particular --><!-- table. -->

### [9.1.3   State Event Fields](https://matrix.org/docs/spec/client_server/r0.6.1#id246)

In addition to the fields of a Room Event, State Events have the following fields.

  
| Key | Type | Description |
| --- | --- | --- |
| state\_key | string | **Required.** A unique key which defines the overwriting semantics for this piece of room state. This value is often a zero-length string. The presence of this key makes this event a State Event. State keys starting with an \@ are reserved for referencing user IDs, such as room members. With the exception of a few events, state events set with a given user's ID as the state key MUST only be set by that user. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |

## [9.2   Size limits](https://matrix.org/docs/spec/client_server/r0.6.1#id247)

The complete event MUST NOT be larger than 65535 bytes, when formatted as a [PDU for the Server-Server protocol](https://matrix.org/docs/spec/server_server/r0.1.4#pdus), including any signatures, and encoded as [Canonical JSON](https://matrix.org/docs/spec/appendices.html#canonical-json).

There are additional restrictions on sizes per key:

* sender MUST NOT exceed 255 bytes \(including domain\).
* room\_id MUST NOT exceed 255 bytes.
* state\_key MUST NOT exceed 255 bytes.
* type MUST NOT exceed 255 bytes.
* event\_id MUST NOT exceed 255 bytes.

Some event types have additional size restrictions which are specified in the description of the event. Additional keys have no limit other than that implied by the total 65 KB limit on events.

## [9.3   Room Events](https://matrix.org/docs/spec/client_server/r0.6.1#id248)

Note

This section is a work in progress.

This specification outlines several standard event types, all of which are prefixed with m.

### [9.3.1   m.room.canonical\_alias](https://matrix.org/docs/spec/client_server/r0.6.1#id249)

_State Event_

state\_key: A zero-length string.

This event is used to inform the room about which alias should be considered the canonical one, and which other aliases point to the room. This could be for display purposes or as suggestion to users which alias to use to advertise and access the room.

| Content Key | Type | Description |
| --- | --- | --- |
| alias | string | The canonical alias for the room. If not present, null, or empty the room should be considered to have no canonical alias. |
| alt\_aliases | \[string\] | Alternative aliases the room advertises. This list can have aliases despite the alias field being null, empty, or otherwise not present. |

Example:

\{
    "content": \{
        "alias": "#somewhere:localhost",
        "alt\_aliases": \[
            "#somewhere:example.org",
            "#myroom:example.com"
        \]
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.canonical\_alias",
    "unsigned": \{
        "age": 1234
    \}
\}

### [9.3.2   m.room.create](https://matrix.org/docs/spec/client_server/r0.6.1#id250)

_State Event_

state\_key: A zero-length string.

This is the first event in a room and cannot be changed. It acts as the root of all other events.

| Content Key | Type | Description |
| --- | --- | --- |
| creator | string | **Required.** The user\_id of the room creator. This is set by the homeserver. |
| m.federate | boolean | Whether users on other servers can join this room. Defaults to true if key does not exist. |
| room\_version | string | The version of the room. Defaults to "1" if the key does not exist. |
| predecessor | Previous Room | A reference to the room this room replaces, if the previous room was upgraded. |

Previous Room
| Previous Room Key | Type | Description |
| --- | --- | --- |
| room\_id | string | **Required.** The ID of the old room. |
| event\_id | string | **Required.** The event ID of the last known event in the old room. |

Example:

\{
    "content": \{
        "creator": "\@example:example.org",
        "m.federate": true,
        "predecessor": \{
            "event\_id": "\$something:example.org",
            "room\_id": "\!oldroom:example.org"
        \},
        "room\_version": "1"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.create",
    "unsigned": \{
        "age": 1234
    \}
\}

### [9.3.3   m.room.join\_rules](https://matrix.org/docs/spec/client_server/r0.6.1#id251)

_State Event_

state\_key: A zero-length string.

A room may be public meaning anyone can join the room without any prior action. Alternatively, it can be invite meaning that a user who wishes to join the room must first receive an invite to the room from someone already inside of the room. Currently, knock and private are reserved keywords which are not implemented.

| Content Key | Type | Description |
| --- | --- | --- |
| join\_rule | enum | **Required.** The type of rules used for users wishing to join this room. One of: \["public", "knock", "invite", "private"\] |

Example:

\{
    "content": \{
        "join\_rule": "public"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.join\_rules",
    "unsigned": \{
        "age": 1234
    \}
\}

### [9.3.4   m.room.member](https://matrix.org/docs/spec/client_server/r0.6.1#id252)

_State Event_

state\_key: The user\_id this membership event relates to. In all cases except for when membership is join, the user ID sending the event does not need to match the user ID in the state\_key, unlike other events. Regular authorisation rules still apply.

Adjusts the membership state for a user in a room. It is preferable to use the membership APIs \(/rooms/\<room id>/invite etc\) when performing membership actions rather than adjusting the state directly as there are a restricted set of valid transformations. For example, user A cannot force user B to join a room, and trying to force this state change directly will fail.

The following membership states are specified:

* invite - The user has been invited to join a room, but has not yet joined it. They may not participate in the room until they join.
* join - The user has joined the room \(possibly after accepting an invite\), and may participate in it.
* leave - The user was once joined to the room, but has since left \(possibly by choice, or possibly by being kicked\).
* ban - The user has been banned from the room, and is no longer allowed to join it until they are un-banned from the room \(by having their membership state set to a value other than ban\).
* knock - This is a reserved word, which currently has no meaning.

The third\_party\_invite property will be set if this invite is an invite event and is the successor of an m.room.third\_party\_invite event, and absent otherwise.

This event may also include an invite\_room\_state key inside the event's unsigned data. If present, this contains an array of StrippedState Events. These events provide information on a subset of state events such as the room name.

The user for which a membership applies is represented by the state\_key. Under some conditions, the sender and state\_key may not match \- this may be interpreted as the sender affecting the membership state of the state\_key user.

The membership for a given user can change over time. The table below represents the various changes over time and how clients and servers must interpret those changes. Previous membership can be retrieved from the prev\_content object on an event. If not present, the user's previous membership must be assumed as leave.

<!-- TODO: Improve how this table is written? We use a csv-table to get around vertical header restrictions. -->

  
|   | to invite | to join | to leave | to ban | to knock |
| --- | --- | --- | --- | --- | --- |
| from invite | No change. | User joined the room. | If the state\_key is the same as the sender, the user rejected the invite. Otherwise, the state\_key user had their invite revoked. | User was banned. | Not implemented. |
| from join | Must never happen. | displayname or avatar\_url changed. | If the state\_key is the same as the sender, the user left. Otherwise, the state\_key user was kicked. | User was kicked and banned. | Not implemented. |
| from leave | New invitation sent. | User joined. | No change. | User was banned. | Not implemented. |
| from ban | Must never happen. | Must never happen. | User was unbanned. | No change. | Not implemented. |
| from knock | Not implemented. | Not implemented. | Not implemented. | Not implemented. | Not implemented. |

EventContent
| EventContent Key | Type | Description |
| --- | --- | --- |
| avatar\_url | string | The avatar URL for this user, if any. |
| displayname | string or null | The display name for this user, if any. |
| membership | enum | **Required.** The membership state of the user. One of: \["invite", "join", "knock", "leave", "ban"\] |
| is\_direct | boolean | Flag indicating if the room containing this event was created with the intention of being a direct chat. See [Direct Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#module-dm). |
| third\_party\_invite | Invite |   |
| unsigned | UnsignedData | Contains optional extra information about the event. |

Invite
| Invite Key | Type | Description |
| --- | --- | --- |
| display\_name | string | **Required.** A name which can be displayed to represent the user instead of their third party identifier |
| signed | signed | **Required.** A block of content which has been signed, which servers can use to verify the event. Clients should ignore this. |

signed
| signed Key | Type | Description |
| --- | --- | --- |
| mxid | string | **Required.** The invited matrix user ID. Must be equal to the user\_id property of the event. |
| signatures | Signatures | **Required.** A single signature from the verifying server, in the format specified by the Signing Events section of the server-server API. |
| token | string | **Required.** The token property of the containing third\_party\_invite object. |

UnsignedData
| UnsignedData Key | Type | Description |
| --- | --- | --- |
| invite\_room\_state | \[StrippedState\] | A subset of the state of the room at the time of the invite, if membership is invite. Note that this state is informational, and SHOULD NOT be trusted; once the client has joined the room, it SHOULD fetch the live state from the server and discard the invite\_room\_state. Also, clients must not rely on any particular state being present here; they SHOULD behave properly \(with possibly a degraded but not a broken experience\) in the absence of any particular events here. If they are set on the room, at least the state for m.room.avatar, m.room.canonical\_alias, m.room.join\_rules, and m.room.name SHOULD be included. |

StrippedState
| StrippedState Key | Type | Description |
| --- | --- | --- |
| content | EventContent | **Required.** The content for the event. |
| state\_key | string | **Required.** The state\_key for the event. |
| type | string | **Required.** The type for the event. |
| sender | string | **Required.** The sender for the event. |

Examples:

\{
    "content": \{
        "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
        "displayname": "Alice Margatroid",
        "membership": "join"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "\@alice:example.org",
    "type": "m.room.member",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
        "displayname": "Alice Margatroid",
        "membership": "invite"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "\@alice:example.org",
    "type": "m.room.member",
    "unsigned": \{
        "age": 1234,
        "invite\_room\_state": \[
            \{
                "content": \{
                    "name": "Example Room"
                \},
                "sender": "\@bob:example.org",
                "state\_key": "",
                "type": "m.room.name"
            \},
            \{
                "content": \{
                    "join\_rule": "invite"
                \},
                "sender": "\@bob:example.org",
                "state\_key": "",
                "type": "m.room.join\_rules"
            \}
        \]
    \}
\}

\{
    "content": \{
        "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
        "displayname": "Alice Margatroid",
        "membership": "invite",
        "third\_party\_invite": \{
            "display\_name": "alice",
            "signed": \{
                "mxid": "\@alice:example.org",
                "signatures": \{
                    "magic.forest": \{
                        "ed25519:3": "fQpGIW1Snz+pwLZu6sTy2aHy/DYWWTspTJRPyNp0PKkymfIsNffysMl6ObMMFdIJhk6g6pwlIqZ54rxo8SLmAg"
                    \}
                \},
                "token": "abc123"
            \}
        \}
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "\@alice:example.org",
    "type": "m.room.member",
    "unsigned": \{
        "age": 1234
    \}
\}

### [9.3.5   m.room.power\_levels](https://matrix.org/docs/spec/client_server/r0.6.1#id253)

_State Event_

state\_key: A zero-length string.

This event specifies the minimum level a user must have in order to perform a certain action. It also specifies the levels of each user in the room.

If a user\_id is in the users list, then that user\_id has the associated power level. Otherwise they have the default level users\_default. If users\_default is not supplied, it is assumed to be 0. If the room contains no m.room.power\_levels event, the room's creator has a power level of 100, and all other users have a power level of 0.

The level required to send a certain event is governed by events, state\_default and events\_default. If an event type is specified in events, then the user must have at least the level specified in order to send that event. If the event type is not supplied, it defaults to events\_default for Message Events and state\_default for State Events.

If there is no state\_default in the m.room.power\_levels event, the state\_default is 50. If there is no events\_default in the m.room.power\_levels event, the events\_default is 0. If the room contains no m.room.power\_levels event, _both_ the state\_default and events\_default are 0.

The power level required to invite a user to the room, kick a user from the room, ban a user from the room, or redact an event, is defined by invite, kick, ban, and redact, respectively. Each of these levels defaults to 50 if they are not specified in the m.room.power\_levels event, or if the room contains no m.room.power\_levels event.

Note

As noted above, in the absence of an m.room.power\_levels event, the state\_default is 0, and all users are considered to have power level 0. That means that **any** member of the room can send an m.room.power\_levels event, changing the permissions in the room.

Server implementations should therefore ensure that each room has an m.room.power\_levels event as soon as it is created. See also the documentation of the /createRoom API.

| Content Key | Type | Description |
| --- | --- | --- |
| ban | integer | The level required to ban a user. Defaults to 50 if unspecified. |
| events | Event power levels | The level required to send specific event types. This is a mapping from event type to power level required. |
| events\_default | integer | The default level required to send message events. Can be overridden by the events key. Defaults to 0 if unspecified. |
| invite | integer | The level required to invite a user. Defaults to 50 if unspecified. |
| kick | integer | The level required to kick a user. Defaults to 50 if unspecified. |
| redact | integer | The level required to redact an event. Defaults to 50 if unspecified. |
| state\_default | integer | The default level required to send state events. Can be overridden by the events key. Defaults to 50 if unspecified. |
| users | User power levels | The power levels for specific users. This is a mapping from user\_id to power level for that user. |
| users\_default | integer | The default power level for every user in the room, unless their user\_id is mentioned in the users key. Defaults to 0 if unspecified. |
| notifications | Notifications | The power level requirements for specific notification types. This is a mapping from key to power level for that notifications key. |

Notifications
| Notifications Key | Type | Description |
| --- | --- | --- |
| room | integer | The level required to trigger an \@room notification. Defaults to 50 if unspecified. |

Example:

\{
    "content": \{
        "ban": 50,
        "events": \{
            "m.room.name": 100,
            "m.room.power\_levels": 100
        \},
        "events\_default": 0,
        "invite": 50,
        "kick": 50,
        "notifications": \{
            "room": 20
        \},
        "redact": 50,
        "state\_default": 50,
        "users": \{
            "\@example:localhost": 100
        \},
        "users\_default": 0
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.power\_levels",
    "unsigned": \{
        "age": 1234
    \}
\}

### [9.3.6   m.room.redaction](https://matrix.org/docs/spec/client_server/r0.6.1#id254)

_Message Event_

Events can be redacted by either room or server admins. Redacting an event means that all keys not required by the protocol are stripped off, allowing admins to remove offensive or illegal content that may have been attached to any event. This cannot be undone, allowing server owners to physically delete the offending data. There is also a concept of a moderator hiding a message event, which can be undone, but cannot be applied to state events. The event that has been redacted is specified in the redacts event level key.

| Content Key | Type | Description |
| --- | --- | --- |
| reason | string | The reason for the redaction, if any. |

Example:

\{
    "content": \{
        "reason": "Spamming"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "redacts": "\$fukweghifu23:localhost",
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.redaction",
    "unsigned": \{
        "age": 1234
    \}
\}

### [9.3.7   Historical events](https://matrix.org/docs/spec/client_server/r0.6.1#id255)

Some events within the m. namespace might appear in rooms, however they serve no significant meaning in this version of the specification. They are:

* m.room.aliases

Previous versions of the specification have more information on these events.

## [9.4   Syncing](https://matrix.org/docs/spec/client_server/r0.6.1#id256)

To read events, the intended flow of operation is for clients to first call the [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) API without a since parameter. This returns the most recent message events for each room, as well as the state of the room at the start of the returned timeline. The response also includes a next\_batch field, which should be used as the value of the since parameter in the next call to /sync. Finally, the response includes, for each room, a prev\_batch field, which can be passed as a start parameter to the [/rooms/\<room\_id>/messages](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-messages) API to retrieve earlier messages.

You can visualise the range of events being returned as:

\[E0\]->\[E1\]->\[E2\]->\[E3\]->\[E4\]->\[E5\]
           \^                      \^
           |                      |
     prev\_batch: '1-2-3'        next\_batch: 'a-b-c'

Clients then receive new events by "long-polling" the homeserver via the /sync API, passing the value of the next\_batch field from the response to the previous call as the since parameter. The client should also pass a timeout parameter. The server will then hold open the HTTP connection for a short period of time waiting for new events, returning early if an event occurs. Only the /sync API \(and the deprecated /events API\) support long-polling in this way.

The response for such an incremental sync can be visualised as:

\[E0\]->\[E1\]->\[E2\]->\[E3\]->\[E4\]->\[E5\]->\[E6\]
                                  \^     \^
                                  |     |
                                  |  next\_batch: 'x-y-z'
                                prev\_batch: 'a-b-c'

Normally, all new events which are visible to the client will appear in the response to the /sync API. However, if a large number of events arrive between calls to /sync, a "limited" timeline is returned, containing only the most recent message events. A state "delta" is also returned, summarising any state changes in the omitted part of the timeline. The client may therefore end up with "gaps" in its knowledge of the message timeline. The client can fill these gaps using the [/rooms/\<room\_id>/messages](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-messages) API. This situation looks like this:

                                  | gap |
                                  | \<-> |
\[E0\]->\[E1\]->\[E2\]->\[E3\]->\[E4\]->\[E5\]->\[E6\]->\[E7\]->\[E8\]->\[E9\]->\[E10\]
                                        \^                        \^
                                        |                        |
                                   prev\_batch: 'd-e-f'       next\_batch: 'u-v-w'

Warning

Events are ordered in this API according to the arrival time of the event on the homeserver. This can conflict with other APIs which order events based on their partial ordering in the event graph. This can result in duplicate events being received \(once per distinct API called\). Clients SHOULD de-duplicate events based on the event ID when this happens.

Note

The /sync API returns a state list which is separate from the timeline. This state list allows clients to keep their model of the room state in sync with that on the server. In the case of an initial \(since\-less\) sync, the state list represents the complete state of the room at the **start** of the returned timeline \(so in the case of a recently-created room whose state fits entirely in the timeline, the state list will be empty\).

In the case of an incremental sync, the state list gives a delta between the state of the room at the since parameter and that at the start of the returned timeline. \(It will therefore be empty unless the timeline was limited.\)

In both cases, it should be noted that the events returned in the state list did **not** necessarily take place just before the returned timeline, so clients should not display them to the user in the timeline.

Rationale

An early design of this specification made the state list represent the room state at the end of the returned timeline, instead of the start. This was unsatisfactory because it led to duplication of events between the state list and the timeline, but more importantly, it made it difficult for clients to show the timeline correctly.

In particular, consider a returned timeline \[M0, S1, M2\], where M0 and M2 are both messages sent by the same user, and S1 is a state event where that user changes their displayname. If the state list represents the room state at the end of the timeline, the client must take a copy of the state dictionary, and _rewind_ S1, in order to correctly calculate the display name for M0.

<!-- TODO-spec
Do we ever support streaming requests? Why not websockets? -->

### [9.4.1   GET /\_matrix/client/r0/sync](https://matrix.org/docs/spec/client_server/r0.6.1#id257)

Synchronise the client's state with the latest state on the server. Clients use this API when they first log in to get an initial snapshot of the state on the server, and then continue to call this API to get incremental deltas to the state, and to receive new messages.

_Note_: This endpoint supports lazy-loading. See [Filtering](https://matrix.org/docs/spec/client_server/r0.6.1#filtering) for more information. Lazy-loading members is only supported on a StateFilter for this endpoint. When lazy-loading is enabled, servers MUST include the syncing user's own membership event when they join a room, or when the full state of rooms is requested, to aid discovering the user's avatar \& displayname.

Like other members, the user's own membership event is eligible for being considered redundant by the server. When a sync is limited, the server MUST return membership events for events in the gap \(between since and the start of the returned timeline\), regardless as to whether or not they are redundant. This ensures that joins/leaves and profile changes which occur during the gap are not lost.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _query parameters_ |
| filter | string | 
The ID of a filter created using the filter API or a filter JSON object encoded as a string. The server will detect whether it is an ID or a JSON object by whether the first character is a "\{" open brace. Passing the JSON inline is best suited to one off requests. Creating a filter using the filter API is recommended for clients that reuse the same filter multiple times, for example in long poll requests.

See [Filtering](https://matrix.org/docs/spec/client_server/r0.6.1#filtering) for more information.

 |
| since | string | A point in time to continue a sync from. |
| full\_state | boolean | 

Controls whether to include the full state for all rooms the user is a member of.

If this is set to true, then all state events will be returned, even if since is non-empty. The timeline will still be limited by the since parameter. In this case, the timeout parameter will be ignored and the query will return immediately, possibly with an empty timeline.

If false, and since is non-empty, only state which has changed since the point indicated by since will be returned.

By default, this is false.

 |
| set\_presence | enum | Controls whether the client is automatically marked as online by polling this API. If this parameter is omitted then the client is automatically marked as online when it uses this API. Otherwise if the parameter is set to "offline" then the client is not marked as being online when it uses this API. When set to "unavailable", the client is marked as being idle. One of: \["offline", "online", "unavailable"\] |
| timeout | integer | 

The maximum time to wait, in milliseconds, before returning this request. If no events \(or other data\) become available before this time elapses, the server will return a response with empty fields.

By default, this is 0, so the server will return immediately even if the response is empty.

 |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| next\_batch | string | **Required.** The batch token to supply in the since param of the next /sync request. |
| rooms | Rooms | Updates to rooms. |
| presence | Presence | The updates to the presence status of other users. |
| account\_data | Account Data | The global private data created by this user. |
| to\_device | ToDevice | Information on the send-to-device messages for the client device, as defined in [Send-to-Device messaging](https://matrix.org/docs/spec/client_server/r0.6.1#send-to-device-sync). |
| device\_lists | DeviceLists | Information on end-to-end device updates, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#device-lists-sync). |
| device\_one\_time\_keys\_count | One-time keys count | Information on end-to-end encryption keys, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#device-lists-sync). |

Rooms
| Parameter | Type | Description |
| --- | --- | --- |
| join | Joined Rooms | The rooms that the user has joined, mapped as room ID to room information. |
| invite | Invited Rooms | The rooms that the user has been invited to, mapped as room ID to room information. |
| leave | Left rooms | The rooms that the user has left or been banned from, mapped as room ID to room information. |

Joined Room
| Parameter | Type | Description |
| --- | --- | --- |
| summary | RoomSummary | Information about the room which clients may need to correctly render it to users. |
| state | State | 
Updates to the state, between the time indicated by the since parameter, and the start of the timeline \(or all state up to the start of the timeline, if since is not given, or full\_state is true\).

N.B. state updates for m.room.member events will be incomplete if lazy\_load\_members is enabled in the /sync filter, and only return the member events required to display the senders of the timeline events in this response.

 |
| timeline | Timeline | The timeline of messages and state changes in the room. |
| ephemeral | Ephemeral | The ephemeral events in the room that aren't recorded in the timeline or state of the room. e.g. typing. |
| account\_data | Account Data | The private data that this user has attached to this room. |
| unread\_notifications | Unread Notification Counts | Counts of unread notifications for this room. See the [Receiving notifications section](https://matrix.org/docs/spec/client_server/r0.6.1#receiving-notifications) for more information on how these are calculated. |

RoomSummary
| Parameter | Type | Description |
| --- | --- | --- |
| m.heroes | \[string\] | 
The users which can be used to generate a room name if the room does not have one. Required if the room's m.room.name or m.room.canonical\_alias state events are unset or empty.

This should be the first 5 members of the room, ordered by stream ordering, which are joined or invited. The list must never include the client's own user ID. When no joined or invited members are available, this should consist of the banned and left users. More than 5 members may be provided, however less than 5 should only be provided when there are less than 5 members to represent.

When lazy-loading room members is enabled, the membership events for the heroes MUST be included in the state, unless they are redundant. When the list of users changes, the server notifies the client by sending a fresh list of heroes. If there are no changes since the last sync, this field may be omitted.

 |
| m.joined\_member\_count | integer | The number of users with membership of join, including the client's own user ID. If this field has not changed since the last sync, it may be omitted. Required otherwise. |
| m.invited\_member\_count | integer | The number of users with membership of invite. If this field has not changed since the last sync, it may be omitted. Required otherwise. |

Ephemeral
| Parameter | Type | Description |
| --- | --- | --- |
| events | \[Event\] | List of events. |

Unread Notification Counts
| Parameter | Type | Description |
| --- | --- | --- |
| highlight\_count | integer | The number of unread notifications for this room with the highlight flag set |
| notification\_count | integer | The total number of unread notifications for this room |

Invited Room
| Parameter | Type | Description |
| --- | --- | --- |
| invite\_state | InviteState | The state of a room that the user has been invited to. These state events may only have the sender, type, state\_key and content keys present. These events do not replace any state that the client already has for the room, for example if the client has archived the room. Instead the client should keep two separate copies of the state: the one from the invite\_state and one from the archived state. If the client joins the room then the current state will be given as a delta against the archived state not the invite\_state. |

InviteState
| Parameter | Type | Description |
| --- | --- | --- |
| events | \[StrippedState\] | The StrippedState events that form the invite state. |

StrippedState
| Parameter | Type | Description |
| --- | --- | --- |
| content | EventContent | **Required.** The content for the event. |
| state\_key | string | **Required.** The state\_key for the event. |
| type | string | **Required.** The type for the event. |
| sender | string | **Required.** The sender for the event. |

Left Room
| Parameter | Type | Description |
| --- | --- | --- |
| state | State | The state updates for the room up to the start of the timeline. |
| timeline | Timeline | The timeline of messages and state changes in the room up to the point when the user left. |
| account\_data | Account Data | The private data that this user has attached to this room. |

State
| Parameter | Type | Description |
| --- | --- | --- |
| events | \[State Event\] | List of events. |

State Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |
| state\_key | string | **Required.** A unique key which defines the overwriting semantics for this piece of room state. This value is often a zero-length string. The presence of this key makes this event a State Event. State keys starting with an \@ are reserved for referencing user IDs, such as room members. With the exception of a few events, state events set with a given user's ID as the state key MUST only be set by that user. |

Timeline
| Parameter | Type | Description |
| --- | --- | --- |
| events | \[Room Event\] | List of events. |
| limited | boolean | True if the number of events returned was limited by the limit on the filter. |
| prev\_batch | string | A token that can be supplied to the from parameter of the rooms/\{roomId\}/messages endpoint. |

Room Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |

UnsignedData
| Parameter | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

Presence
| Parameter | Type | Description |
| --- | --- | --- |
| events | \[Event\] | List of events. |

Account Data
| Parameter | Type | Description |
| --- | --- | --- |
| events | \[Event\] | List of events. |

Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |

Example request:

GET /\_matrix/client/r0/sync\?filter=66696p746572\&since=s72594\_4483\_1934\&full\_state=false\&set\_presence=offline\&timeout=30000 HTTP/1.1

Response:

**Status code 200:**

The initial snapshot or delta for the client to use to update their state.

Example

\{
  "next\_batch": "s72595\_4483\_1934",
  "presence": \{
    "events": \[
      \{
        "content": \{
          "avatar\_url": "mxc://localhost:wefuiwegh8742w",
          "last\_active\_ago": 2478593,
          "presence": "online",
          "currently\_active": false,
          "status\_msg": "Making cupcakes"
        \},
        "type": "m.presence",
        "sender": "\@example:localhost"
      \}
    \]
  \},
  "account\_data": \{
    "events": \[
      \{
        "type": "org.example.custom.config",
        "content": \{
          "custom\_config\_key": "custom\_config\_value"
        \}
      \}
    \]
  \},
  "rooms": \{
    "join": \{
      "\!726s6s6q:example.com": \{
        "summary": \{
          "m.heroes": \[
            "\@alice:example.com",
            "\@bob:example.com"
          \],
          "m.joined\_member\_count": 2,
          "m.invited\_member\_count": 0
        \},
        "state": \{
          "events": \[
            \{
              "content": \{
                "membership": "join",
                "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
                "displayname": "Alice Margatroid"
              \},
              "type": "m.room.member",
              "event\_id": "\$143273582443PhrSn:example.org",
              "room\_id": "\!726s6s6q:example.com",
              "sender": "\@example:example.org",
              "origin\_server\_ts": 1432735824653,
              "unsigned": \{
                "age": 1234
              \},
              "state\_key": "\@alice:example.org"
            \}
          \]
        \},
        "timeline": \{
          "events": \[
            \{
              "content": \{
                "membership": "join",
                "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
                "displayname": "Alice Margatroid"
              \},
              "type": "m.room.member",
              "event\_id": "\$143273582443PhrSn:example.org",
              "room\_id": "\!726s6s6q:example.com",
              "sender": "\@example:example.org",
              "origin\_server\_ts": 1432735824653,
              "unsigned": \{
                "age": 1234
              \},
              "state\_key": "\@alice:example.org"
            \},
            \{
              "content": \{
                "body": "This is an example text message",
                "msgtype": "m.text",
                "format": "org.matrix.custom.html",
                "formatted\_body": "\<b>This is an example text message\</b>"
              \},
              "type": "m.room.message",
              "event\_id": "\$143273582443PhrSn:example.org",
              "room\_id": "\!726s6s6q:example.com",
              "sender": "\@example:example.org",
              "origin\_server\_ts": 1432735824653,
              "unsigned": \{
                "age": 1234
              \}
            \}
          \],
          "limited": true,
          "prev\_batch": "t34-23535\_0\_0"
        \},
        "ephemeral": \{
          "events": \[
            \{
              "content": \{
                "user\_ids": \[
                  "\@alice:matrix.org",
                  "\@bob:example.com"
                \]
              \},
              "type": "m.typing",
              "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org"
            \}
          \]
        \},
        "account\_data": \{
          "events": \[
            \{
              "content": \{
                "tags": \{
                  "u.work": \{
                    "order": 0.9
                  \}
                \}
              \},
              "type": "m.tag"
            \},
            \{
              "type": "org.example.custom.room.config",
              "content": \{
                "custom\_config\_key": "custom\_config\_value"
              \}
            \}
          \]
        \}
      \}
    \},
    "invite": \{
      "\!696r7674:example.com": \{
        "invite\_state": \{
          "events": \[
            \{
              "sender": "\@alice:example.com",
              "type": "m.room.name",
              "state\_key": "",
              "content": \{
                "name": "My Room Name"
              \}
            \},
            \{
              "sender": "\@alice:example.com",
              "type": "m.room.member",
              "state\_key": "\@bob:example.com",
              "content": \{
                "membership": "invite"
              \}
            \}
          \]
        \}
      \}
    \},
    "leave": \{\}
  \}
\}

### [9.4.2   Deprecated: GET /\_matrix/client/r0/events](https://matrix.org/docs/spec/client_server/r0.6.1#id258)

Warning

This API is deprecated and will be removed from a future release.

This will listen for new events and return them to the caller. This will block until an event is received, or until the timeout is reached.

This endpoint was deprecated in r0 of this specification. Clients should instead call the [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) API with a since parameter. See the [migration guide](https://matrix.org/docs/guides/client-server-migrating-from-v1.html#deprecated-endpoints).

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _query parameters_ |
| from | string | The token to stream from. This token is either from a previous request to this API or from the initial sync API. |
| timeout | integer | The maximum time in milliseconds to wait for an event. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| start | string | A token which correlates to the first value in chunk. This is usually the same token supplied to from=. |
| end | string | A token which correlates to the last value in chunk. This token should be used in the next request to /events. |
| chunk | \[Event\] | An array of events. |

Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |

UnsignedData
| Parameter | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

Example request:

GET /\_matrix/client/r0/events\?from=s3456\_9\_0\&timeout=35000 HTTP/1.1

Responses:

**Status code 200:**

The events received, which may be none.

Example

\{
  "start": "s3456\_9\_0",
  "end": "s3457\_9\_0",
  "chunk": \[
    \{
      "content": \{
        "body": "This is an example text message",
        "msgtype": "m.text",
        "format": "org.matrix.custom.html",
        "formatted\_body": "\<b>This is an example text message\</b>"
      \},
      "type": "m.room.message",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \}
    \}
  \]
\}

**Status code 400:**

Bad pagination from parameter.

### [9.4.3   Deprecated: GET /\_matrix/client/r0/initialSync](https://matrix.org/docs/spec/client_server/r0.6.1#id259)

Warning

This API is deprecated and will be removed from a future release.

This returns the full state for this user, with an optional limit on the number of messages per room to return.

This endpoint was deprecated in r0 of this specification. Clients should instead call the [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) API with no since parameter. See the [migration guide](https://matrix.org/docs/guides/client-server-migrating-from-v1.html#deprecated-endpoints).

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _query parameters_ |
| limit | integer | The maximum number of messages to return for each room. |
| archived | boolean | Whether to include rooms that the user has left. If false then only rooms that the user has been invited to or has joined are included. If set to true then rooms that the user has left are included as well. By default this is false. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| end | string | **Required.** A token which correlates to the last value in chunk. This token should be used with the /events API to listen for new events. |
| presence | \[Event\] | **Required.** A list of presence events. |
| rooms | \[RoomInfo\] | **Required.** |
| account\_data | \[Event\] | The global private data created by this user. |

RoomInfo
| Parameter | Type | Description |
| --- | --- | --- |
| room\_id | string | **Required.** The ID of this room. |
| membership | enum | **Required.** The user's membership state in this room. One of: \["invite", "join", "leave", "ban"\] |
| invite | InviteEvent | The invite event if membership is invite |
| messages | PaginationChunk | The pagination chunk for this room. |
| state | \[StateEvent\] | If the user is a member of the room this will be the current state of the room as a list of events. If the user has left the room this will be the state of the room when they left it. |
| visibility | enum | Whether this room is visible to the /publicRooms API or not." One of: \["private", "public"\] |
| account\_data | \[Event\] | The private data that this user has attached to this room. |

InviteEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | EventContent | **Required.** |
| type | enum | **Required.** Must be 'm.room.member'. |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |
| state\_key | string | **Required.** The user\_id this membership event relates to. In all cases except for when membership is join, the user ID sending the event does not need to match the user ID in the state\_key, unlike other events. Regular authorisation rules still apply. |

EventContent
| Parameter | Type | Description |
| --- | --- | --- |
| avatar\_url | string | The avatar URL for this user, if any. |
| displayname | string or null | The display name for this user, if any. |
| membership | enum | **Required.** The membership state of the user. One of: \["invite", "join", "knock", "leave", "ban"\] |
| is\_direct | boolean | Flag indicating if the room containing this event was created with the intention of being a direct chat. See [Direct Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#module-dm). |
| third\_party\_invite | Invite |   |
| unsigned | UnsignedData | Contains optional extra information about the event. |

Invite
| Parameter | Type | Description |
| --- | --- | --- |
| display\_name | string | **Required.** A name which can be displayed to represent the user instead of their third party identifier |
| signed | signed | **Required.** A block of content which has been signed, which servers can use to verify the event. Clients should ignore this. |

signed
| Parameter | Type | Description |
| --- | --- | --- |
| mxid | string | **Required.** The invited matrix user ID. Must be equal to the user\_id property of the event. |
| signatures | Signatures | **Required.** A single signature from the verifying server, in the format specified by the Signing Events section of the server-server API. |
| token | string | **Required.** The token property of the containing third\_party\_invite object. |

StrippedState
| Parameter | Type | Description |
| --- | --- | --- |
| content | EventContent | **Required.** The content for the event. |
| state\_key | string | **Required.** The state\_key for the event. |
| type | string | **Required.** The type for the event. |
| sender | string | **Required.** The sender for the event. |

PaginationChunk
| Parameter | Type | Description |
| --- | --- | --- |
| start | string | **Required.** A token which correlates to the first value in chunk. Used for pagination. |
| end | string | **Required.** A token which correlates to the last value in chunk. Used for pagination. |
| chunk | \[RoomEvent\] | **Required.** If the user is a member of the room this will be a list of the most recent messages for this room. If the user has left the room this will be the messages that preceeded them leaving. This array will consist of at most limit elements. |

RoomEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |

StateEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |
| state\_key | string | **Required.** A unique key which defines the overwriting semantics for this piece of room state. This value is often a zero-length string. The presence of this key makes this event a State Event. State keys starting with an \@ are reserved for referencing user IDs, such as room members. With the exception of a few events, state events set with a given user's ID as the state key MUST only be set by that user. |

UnsignedData
| Parameter | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |

Example request:

GET /\_matrix/client/r0/initialSync\?limit=2\&archived=true HTTP/1.1

Responses:

**Status code 200:**

The user's current state.

Example

\{
  "end": "s3456\_9\_0",
  "presence": \[
    \{
      "content": \{
        "avatar\_url": "mxc://localhost:wefuiwegh8742w",
        "last\_active\_ago": 2478593,
        "presence": "online",
        "currently\_active": false,
        "status\_msg": "Making cupcakes"
      \},
      "type": "m.presence",
      "sender": "\@example:localhost"
    \}
  \],
  "account\_data": \[
    \{
      "type": "org.example.custom.config",
      "content": \{
        "custom\_config\_key": "custom\_config\_value"
      \}
    \}
  \],
  "rooms": \[
    \{
      "membership": "join",
      "messages": \{
        "chunk": \[
          \{
            "content": \{
              "body": "This is an example text message",
              "msgtype": "m.text",
              "format": "org.matrix.custom.html",
              "formatted\_body": "\<b>This is an example text message\</b>"
            \},
            "type": "m.room.message",
            "event\_id": "\$143273582443PhrSn:example.org",
            "room\_id": "\!TmaZBKYIFrIPVGoUYp:localhost",
            "sender": "\@example:example.org",
            "origin\_server\_ts": 1432735824653,
            "unsigned": \{
              "age": 1234
            \}
          \},
          \{
            "content": \{
              "body": "Gangnam Style",
              "url": "mxc://example.org/a526eYUSFFxlgbQYZmo442",
              "info": \{
                "thumbnail\_url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe",
                "thumbnail\_info": \{
                  "mimetype": "image/jpeg",
                  "size": 46144,
                  "w": 300,
                  "h": 300
                \},
                "w": 480,
                "h": 320,
                "duration": 2140786,
                "size": 1563685,
                "mimetype": "video/mp4"
              \},
              "msgtype": "m.video"
            \},
            "type": "m.room.message",
            "event\_id": "\$143273582443PhrSn:example.org",
            "room\_id": "\!TmaZBKYIFrIPVGoUYp:localhost",
            "sender": "\@example:example.org",
            "origin\_server\_ts": 1432735824653,
            "unsigned": \{
              "age": 1234
            \}
          \}
        \],
        "end": "s3456\_9\_0",
        "start": "t44-3453\_9\_0"
      \},
      "room\_id": "\!TmaZBKYIFrIPVGoUYp:localhost",
      "state": \[
        \{
          "content": \{
            "join\_rule": "public"
          \},
          "type": "m.room.join\_rules",
          "event\_id": "\$143273582443PhrSn:example.org",
          "room\_id": "\!TmaZBKYIFrIPVGoUYp:localhost",
          "sender": "\@example:example.org",
          "origin\_server\_ts": 1432735824653,
          "unsigned": \{
            "age": 1234
          \},
          "state\_key": ""
        \},
        \{
          "content": \{
            "membership": "join",
            "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
            "displayname": "Alice Margatroid"
          \},
          "type": "m.room.member",
          "event\_id": "\$143273582443PhrSn:example.org",
          "room\_id": "\!TmaZBKYIFrIPVGoUYp:localhost",
          "sender": "\@example:example.org",
          "origin\_server\_ts": 1432735824653,
          "unsigned": \{
            "age": 1234
          \},
          "state\_key": "\@alice:example.org"
        \},
        \{
          "content": \{
            "creator": "\@example:example.org",
            "room\_version": "1",
            "m.federate": true,
            "predecessor": \{
              "event\_id": "\$something:example.org",
              "room\_id": "\!oldroom:example.org"
            \}
          \},
          "type": "m.room.create",
          "event\_id": "\$143273582443PhrSn:example.org",
          "room\_id": "\!TmaZBKYIFrIPVGoUYp:localhost",
          "sender": "\@example:example.org",
          "origin\_server\_ts": 1432735824653,
          "unsigned": \{
            "age": 1234
          \},
          "state\_key": ""
        \},
        \{
          "content": \{
            "ban": 50,
            "events": \{
              "m.room.name": 100,
              "m.room.power\_levels": 100
            \},
            "events\_default": 0,
            "invite": 50,
            "kick": 50,
            "redact": 50,
            "state\_default": 50,
            "users": \{
              "\@example:localhost": 100
            \},
            "users\_default": 0,
            "notifications": \{
              "room": 20
            \}
          \},
          "type": "m.room.power\_levels",
          "event\_id": "\$143273582443PhrSn:example.org",
          "room\_id": "\!TmaZBKYIFrIPVGoUYp:localhost",
          "sender": "\@example:example.org",
          "origin\_server\_ts": 1432735824653,
          "unsigned": \{
            "age": 1234
          \},
          "state\_key": ""
        \}
      \],
      "visibility": "private",
      "account\_data": \[
        \{
          "type": "m.tag",
          "content": \{
            "tags": \{
              "work": \{
                "order": 1
              \}
            \}
          \}
        \},
        \{
          "type": "org.example.custom.room.config",
          "content": \{
            "custom\_config\_key": "custom\_config\_value"
          \}
        \}
      \]
    \}
  \]
\}

**Status code 404:**

There is no avatar URL for this user or this user does not exist.

### [9.4.4   Deprecated: GET /\_matrix/client/r0/events/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id260)

Warning

This API is deprecated and will be removed from a future release.

Get a single event based on event\_id. You must have permission to retrieve this event e.g. by being a member in the room for this event.

This endpoint was deprecated in r0 of this specification. Clients should instead call the [/rooms/\{roomId\}/event/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-event-eventid) API or the [/rooms/\{roomId\}/context/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-rooms-roomid-context-eventid) API.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| eventId | string | **Required.** The event ID to get. |

Response format:

Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |

Example request:

GET /\_matrix/client/r0/events/\%24asfDuShaf7Gafaw\%3Amatrix.org HTTP/1.1

Responses:

**Status code 200:**

The full event.

Example

\{
  "content": \{
    "body": "This is an example text message",
    "msgtype": "m.text",
    "format": "org.matrix.custom.html",
    "formatted\_body": "\<b>This is an example text message\</b>"
  \},
  "type": "m.room.message",
  "event\_id": "\$143273582443PhrSn:example.org",
  "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
  "sender": "\@example:example.org",
  "origin\_server\_ts": 1432735824653,
  "unsigned": \{
    "age": 1234
  \}
\}

**Status code 404:**

The event was not found or you do not have permission to read this event.

## [9.5   Getting events for a room](https://matrix.org/docs/spec/client_server/r0.6.1#id261)

There are several APIs provided to GET events for a room:

### [9.5.1   GET /\_matrix/client/r0/rooms/\{roomId\}/event/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id262)

Get a single event based on roomId/eventId. You must have permission to retrieve this event e.g. by being a member in the room for this event.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The ID of the room the event is in. |
| eventId | string | **Required.** The event ID to get. |

Response format:

Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |

Example request:

GET /\_matrix/client/r0/rooms/\%21636q39766251\%3Amatrix.org/event/\%24asfDuShaf7Gafaw\%3Amatrix.org HTTP/1.1

Responses:

**Status code 200:**

The full event.

Example

\{
  "content": \{
    "body": "This is an example text message",
    "msgtype": "m.text",
    "format": "org.matrix.custom.html",
    "formatted\_body": "\<b>This is an example text message\</b>"
  \},
  "type": "m.room.message",
  "event\_id": "\$143273582443PhrSn:example.org",
  "room\_id": "\!636q39766251:matrix.org",
  "sender": "\@example:example.org",
  "origin\_server\_ts": 1432735824653,
  "unsigned": \{
    "age": 1234
  \}
\}

**Status code 404:**

The event was not found or you do not have permission to read this event.

Example

\{
  "errcode": "M\_NOT\_FOUND",
  "error": "Event not found."
\}

### [9.5.2   GET /\_matrix/client/r0/rooms/\{roomId\}/state/\{eventType\}/\{stateKey\}](https://matrix.org/docs/spec/client_server/r0.6.1#id263)

<!-- For backwards compatibility with older links... -->

Looks up the contents of a state event in a room. If the user is joined to the room then the state is taken from the current state of the room. If the user has left the room then the state is taken from the state of the room when they left.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to look up the state in. |
| eventType | string | **Required.** The type of state to look up. |
| stateKey | string | **Required.** The key of the state to look up. Defaults to an empty string. When an empty string, the trailing slash on this endpoint is optional. |

Example request:

GET /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/state/m.room.name/ HTTP/1.1

Responses:

**Status code 200:**

The content of the state event.

Example

\{
  "name": "Example room name"
\}

**Status code 403:**

You aren't a member of the room and weren't previously a member of the room.

**Status code 404:**

The room has no state with the given type or key.

### [9.5.3   GET /\_matrix/client/r0/rooms/\{roomId\}/state](https://matrix.org/docs/spec/client_server/r0.6.1#id264)

Get the state events for the current state of a room.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to look up the state for. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| \<body> | \[StateEvent\] | If the user is a member of the room this will be the current state of the room as a list of events. If the user has left the room then this will be the state of the room when they left as a list of events. |

StateEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |
| state\_key | string | **Required.** A unique key which defines the overwriting semantics for this piece of room state. This value is often a zero-length string. The presence of this key makes this event a State Event. State keys starting with an \@ are reserved for referencing user IDs, such as room members. With the exception of a few events, state events set with a given user's ID as the state key MUST only be set by that user. |

UnsignedData
| Parameter | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

Example request:

GET /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/state HTTP/1.1

Responses:

**Status code 200:**

The current state of the room

Example

\[
  \{
    "content": \{
      "join\_rule": "public"
    \},
    "type": "m.room.join\_rules",
    "event\_id": "\$143273582443PhrSn:example.org",
    "room\_id": "\!636q39766251:example.com",
    "sender": "\@example:example.org",
    "origin\_server\_ts": 1432735824653,
    "unsigned": \{
      "age": 1234
    \},
    "state\_key": ""
  \},
  \{
    "content": \{
      "membership": "join",
      "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
      "displayname": "Alice Margatroid"
    \},
    "type": "m.room.member",
    "event\_id": "\$143273582443PhrSn:example.org",
    "room\_id": "\!636q39766251:example.com",
    "sender": "\@example:example.org",
    "origin\_server\_ts": 1432735824653,
    "unsigned": \{
      "age": 1234
    \},
    "state\_key": "\@alice:example.org"
  \},
  \{
    "content": \{
      "creator": "\@example:example.org",
      "room\_version": "1",
      "m.federate": true,
      "predecessor": \{
        "event\_id": "\$something:example.org",
        "room\_id": "\!oldroom:example.org"
      \}
    \},
    "type": "m.room.create",
    "event\_id": "\$143273582443PhrSn:example.org",
    "room\_id": "\!636q39766251:example.com",
    "sender": "\@example:example.org",
    "origin\_server\_ts": 1432735824653,
    "unsigned": \{
      "age": 1234
    \},
    "state\_key": ""
  \},
  \{
    "content": \{
      "ban": 50,
      "events": \{
        "m.room.name": 100,
        "m.room.power\_levels": 100
      \},
      "events\_default": 0,
      "invite": 50,
      "kick": 50,
      "redact": 50,
      "state\_default": 50,
      "users": \{
        "\@example:localhost": 100
      \},
      "users\_default": 0,
      "notifications": \{
        "room": 20
      \}
    \},
    "type": "m.room.power\_levels",
    "event\_id": "\$143273582443PhrSn:example.org",
    "room\_id": "\!636q39766251:example.com",
    "sender": "\@example:example.org",
    "origin\_server\_ts": 1432735824653,
    "unsigned": \{
      "age": 1234
    \},
    "state\_key": ""
  \}
\]

**Status code 403:**

You aren't a member of the room and weren't previously a member of the room.

### [9.5.4   GET /\_matrix/client/r0/rooms/\{roomId\}/members](https://matrix.org/docs/spec/client_server/r0.6.1#id265)

Get the list of members for this room.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to get the member events for. |
| _query parameters_ |
| at | string | The point in time \(pagination token\) to return members for in the room. This token can be obtained from a prev\_batch token returned for each room by the sync API. Defaults to the current state of the room, as determined by the server. |
| membership | enum | The kind of membership to filter for. Defaults to no filtering if unspecified. When specified alongside not\_membership, the two parameters create an 'or' condition: either the membership _is_ the same as membership **or** _is not_ the same as not\_membership. One of: \["join", "invite", "leave", "ban"\] |
| not\_membership | enum | The kind of membership to exclude from the results. Defaults to no filtering if unspecified. One of: \["join", "invite", "leave", "ban"\] |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| chunk | \[MemberEvent\] |   |

MemberEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | EventContent | **Required.** |
| type | enum | **Required.** Must be 'm.room.member'. |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |
| state\_key | string | **Required.** The user\_id this membership event relates to. In all cases except for when membership is join, the user ID sending the event does not need to match the user ID in the state\_key, unlike other events. Regular authorisation rules still apply. |

EventContent
| Parameter | Type | Description |
| --- | --- | --- |
| avatar\_url | string | The avatar URL for this user, if any. |
| displayname | string or null | The display name for this user, if any. |
| membership | enum | **Required.** The membership state of the user. One of: \["invite", "join", "knock", "leave", "ban"\] |
| is\_direct | boolean | Flag indicating if the room containing this event was created with the intention of being a direct chat. See [Direct Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#module-dm). |
| third\_party\_invite | Invite |   |
| unsigned | UnsignedData | Contains optional extra information about the event. |

Invite
| Parameter | Type | Description |
| --- | --- | --- |
| display\_name | string | **Required.** A name which can be displayed to represent the user instead of their third party identifier |
| signed | signed | **Required.** A block of content which has been signed, which servers can use to verify the event. Clients should ignore this. |

signed
| Parameter | Type | Description |
| --- | --- | --- |
| mxid | string | **Required.** The invited matrix user ID. Must be equal to the user\_id property of the event. |
| signatures | Signatures | **Required.** A single signature from the verifying server, in the format specified by the Signing Events section of the server-server API. |
| token | string | **Required.** The token property of the containing third\_party\_invite object. |

StrippedState
| Parameter | Type | Description |
| --- | --- | --- |
| content | EventContent | **Required.** The content for the event. |
| state\_key | string | **Required.** The state\_key for the event. |
| type | string | **Required.** The type for the event. |
| sender | string | **Required.** The sender for the event. |

UnsignedData
| Parameter | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

Example request:

GET /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/members\?at=YWxsCgpOb25lLDM1ODcwOA\&membership=join\&not\_membership=leave HTTP/1.1

Responses:

**Status code 200:**

A list of members of the room. If you are joined to the room then this will be the current members of the room. If you have left the room then this will be the members of the room when you left.

Example

\{
  "chunk": \[
    \{
      "content": \{
        "membership": "join",
        "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
        "displayname": "Alice Margatroid"
      \},
      "type": "m.room.member",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \},
      "state\_key": "\@alice:example.org"
    \}
  \]
\}

**Status code 403:**

You aren't a member of the room and weren't previously a member of the room.

### [9.5.5   GET /\_matrix/client/r0/rooms/\{roomId\}/joined\_members](https://matrix.org/docs/spec/client_server/r0.6.1#id266)

This API returns a map of MXIDs to member info objects for members of the room. The current user must be in the room for it to work, unless it is an Application Service in which case any of the AS's users must be in the room. This API is primarily for Application Services and should be faster to respond than /members as it can be implemented more efficiently on the server.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to get the members of. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| joined | \{string: RoomMember\} | A map from user ID to a RoomMember object. |

RoomMember
| Parameter | Type | Description |
| --- | --- | --- |
| display\_name | string | The display name of the user this object is representing. |
| avatar\_url | string | The mxc avatar url of the user this object is representing. |

Example request:

GET /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/joined\_members HTTP/1.1

Responses:

**Status code 200:**

A map of MXID to room member objects.

Example

\{
  "joined": \{
    "\@bar:example.com": \{
      "display\_name": "Bar",
      "avatar\_url": "mxc://riot.ovh/printErCATzZijQsSDWorRaK"
    \}
  \}
\}

**Status code 403:**

You aren't a member of the room.

### [9.5.6   GET /\_matrix/client/r0/rooms/\{roomId\}/messages](https://matrix.org/docs/spec/client_server/r0.6.1#id267)

This API returns a list of message and state events for a room. It uses pagination query parameters to paginate history in the room.

_Note_: This endpoint supports lazy-loading of room member events. See [Lazy-loading room members](https://matrix.org/docs/spec/client_server/r0.6.1#lazy-loading-room-members) for more information.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to get events from. |
| _query parameters_ |
| from | string | **Required.** The token to start returning events from. This token can be obtained from a prev\_batch token returned for each room by the sync API, or from a start or end token returned by a previous request to this endpoint. |
| to | string | The token to stop returning events at. This token can be obtained from a prev\_batch token returned for each room by the sync endpoint, or from a start or end token returned by a previous request to this endpoint. |
| dir | enum | **Required.** The direction to return events from. One of: \["b", "f"\] |
| limit | integer | The maximum number of events to return. Default: 10. |
| filter | string | A JSON RoomEventFilter to filter returned events with. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| start | string | The token the pagination starts from. If dir=b this will be the token supplied in from. |
| end | string | The token the pagination ends at. If dir=b this token should be used again to request even earlier events. |
| chunk | \[RoomEvent\] | A list of room events. The order depends on the dir parameter. For dir=b events will be in reverse-chronological order, for dir=f in chronological order, so that events start at the from point. |
| state | \[RoomStateEvent\] | 
A list of state events relevant to showing the chunk. For example, if lazy\_load\_members is enabled in the filter then this may contain the membership events for the senders of events in the chunk.

Unless include\_redundant\_members is true, the server may remove membership events which would have already been sent to the client in prior calls to this endpoint, assuming the membership of those members has not changed.

 |

RoomEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |

RoomStateEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |
| state\_key | string | **Required.** A unique key which defines the overwriting semantics for this piece of room state. This value is often a zero-length string. The presence of this key makes this event a State Event. State keys starting with an \@ are reserved for referencing user IDs, such as room members. With the exception of a few events, state events set with a given user's ID as the state key MUST only be set by that user. |

UnsignedData
| Parameter | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

Example request:

GET /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/messages\?from=s345\_678\_333\&dir=b\&limit=3\&filter=\%7B\%22contains\_url\%22\%3Atrue\%7D HTTP/1.1

Responses:

**Status code 200:**

A list of messages with a new token to request more.

Example

\{
  "start": "t47429-4392820\_219380\_26003\_2265",
  "end": "t47409-4357353\_219380\_26003\_2265",
  "chunk": \[
    \{
      "content": \{
        "body": "This is an example text message",
        "msgtype": "m.text",
        "format": "org.matrix.custom.html",
        "formatted\_body": "\<b>This is an example text message\</b>"
      \},
      "type": "m.room.message",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \}
    \},
    \{
      "content": \{
        "name": "The room name"
      \},
      "type": "m.room.name",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \},
      "state\_key": ""
    \},
    \{
      "content": \{
        "body": "Gangnam Style",
        "url": "mxc://example.org/a526eYUSFFxlgbQYZmo442",
        "info": \{
          "thumbnail\_url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe",
          "thumbnail\_info": \{
            "mimetype": "image/jpeg",
            "size": 46144,
            "w": 300,
            "h": 300
          \},
          "w": 480,
          "h": 320,
          "duration": 2140786,
          "size": 1563685,
          "mimetype": "video/mp4"
        \},
        "msgtype": "m.video"
      \},
      "type": "m.room.message",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \}
    \}
  \]
\}

**Status code 403:**

You aren't a member of the room.

### [9.5.7   Deprecated: GET /\_matrix/client/r0/rooms/\{roomId\}/initialSync](https://matrix.org/docs/spec/client_server/r0.6.1#id268)

Warning

This API is deprecated and will be removed from a future release.

Get a copy of the current state and the most recent messages in a room.

This endpoint was deprecated in r0 of this specification. There is no direct replacement; the relevant information is returned by the [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) API. See the [migration guide](https://matrix.org/docs/guides/client-server-migrating-from-v1.html#deprecated-endpoints).

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to get the data. |

Response format:

RoomInfo
| Parameter | Type | Description |
| --- | --- | --- |
| room\_id | string | **Required.** The ID of this room. |
| membership | enum | The user's membership state in this room. One of: \["invite", "join", "leave", "ban"\] |
| messages | PaginationChunk | The pagination chunk for this room. |
| state | \[StateEvent\] | If the user is a member of the room this will be the current state of the room as a list of events. If the user has left the room this will be the state of the room when they left it. |
| visibility | enum | Whether this room is visible to the /publicRooms API or not." One of: \["private", "public"\] |
| account\_data | \[Event\] | The private data that this user has attached to this room. |

PaginationChunk
| Parameter | Type | Description |
| --- | --- | --- |
| start | string | **Required.** A token which correlates to the first value in chunk. Used for pagination. |
| end | string | **Required.** A token which correlates to the last value in chunk. Used for pagination. |
| chunk | \[RoomEvent\] | **Required.** If the user is a member of the room this will be a list of the most recent messages for this room. If the user has left the room this will be the messages that preceeded them leaving. This array will consist of at most limit elements. |

RoomEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |

StateEvent
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |
| event\_id | string | **Required.** The globally unique event identifier. |
| sender | string | **Required.** Contains the fully-qualified ID of the user who sent this event. |
| origin\_server\_ts | integer | **Required.** Timestamp in milliseconds on originating homeserver when this event was sent. |
| unsigned | UnsignedData | Contains optional extra information about the event. |
| room\_id | string | **Required.** The ID of the room associated with this event. Will not be present on events that arrive through /sync, despite being required everywhere else. |
| prev\_content | EventContent | Optional. The previous content for this event. If there is no previous content, this key will be missing. |
| state\_key | string | **Required.** A unique key which defines the overwriting semantics for this piece of room state. This value is often a zero-length string. The presence of this key makes this event a State Event. State keys starting with an \@ are reserved for referencing user IDs, such as room members. With the exception of a few events, state events set with a given user's ID as the state key MUST only be set by that user. |

UnsignedData
| Parameter | Type | Description |
| --- | --- | --- |
| age | integer | The time in milliseconds that has elapsed since the event was sent. This field is generated by the local homeserver, and may be incorrect if the local time on at least one of the two servers is out of sync, which can cause the age to either be negative or greater than it actually is. |
| redacted\_because | Event | Optional. The event that redacted this event, if any. |
| transaction\_id | string | The client-supplied transaction ID, if the client being given the event is the same one which sent it. |

Event
| Parameter | Type | Description |
| --- | --- | --- |
| content | object | **Required.** The fields in this object will vary depending on the type of event. When interacting with the REST API, this is the HTTP body. |
| type | string | **Required.** The type of event. This SHOULD be namespaced similar to Java package naming conventions e.g. 'com.example.subdomain.event.type' |

Example request:

GET /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/initialSync HTTP/1.1

Responses:

**Status code 200:**

The current state of the room

Example

\{
  "membership": "join",
  "messages": \{
    "chunk": \[
      \{
        "content": \{
          "body": "This is an example text message",
          "msgtype": "m.text",
          "format": "org.matrix.custom.html",
          "formatted\_body": "\<b>This is an example text message\</b>"
        \},
        "type": "m.room.message",
        "event\_id": "\$143273582443PhrSn:example.org",
        "room\_id": "\!636q39766251:example.com",
        "sender": "\@example:example.org",
        "origin\_server\_ts": 1432735824653,
        "unsigned": \{
          "age": 1234
        \}
      \},
      \{
        "content": \{
          "body": "something-important.doc",
          "filename": "something-important.doc",
          "info": \{
            "mimetype": "application/msword",
            "size": 46144
          \},
          "msgtype": "m.file",
          "url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe"
        \},
        "type": "m.room.message",
        "event\_id": "\$143273582443PhrSn:example.org",
        "room\_id": "\!636q39766251:example.com",
        "sender": "\@example:example.org",
        "origin\_server\_ts": 1432735824653,
        "unsigned": \{
          "age": 1234
        \}
      \}
    \],
    "end": "s3456\_9\_0",
    "start": "t44-3453\_9\_0"
  \},
  "room\_id": "\!636q39766251:example.com",
  "state": \[
    \{
      "content": \{
        "join\_rule": "public"
      \},
      "type": "m.room.join\_rules",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \},
      "state\_key": ""
    \},
    \{
      "content": \{
        "membership": "join",
        "avatar\_url": "mxc://example.org/SEsfnsuifSDFSSEF",
        "displayname": "Alice Margatroid"
      \},
      "type": "m.room.member",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \},
      "state\_key": "\@alice:example.org"
    \},
    \{
      "content": \{
        "creator": "\@example:example.org",
        "room\_version": "1",
        "m.federate": true,
        "predecessor": \{
          "event\_id": "\$something:example.org",
          "room\_id": "\!oldroom:example.org"
        \}
      \},
      "type": "m.room.create",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \},
      "state\_key": ""
    \},
    \{
      "content": \{
        "ban": 50,
        "events": \{
          "m.room.name": 100,
          "m.room.power\_levels": 100
        \},
        "events\_default": 0,
        "invite": 50,
        "kick": 50,
        "redact": 50,
        "state\_default": 50,
        "users": \{
          "\@example:localhost": 100
        \},
        "users\_default": 0,
        "notifications": \{
          "room": 20
        \}
      \},
      "type": "m.room.power\_levels",
      "event\_id": "\$143273582443PhrSn:example.org",
      "room\_id": "\!636q39766251:example.com",
      "sender": "\@example:example.org",
      "origin\_server\_ts": 1432735824653,
      "unsigned": \{
        "age": 1234
      \},
      "state\_key": ""
    \}
  \],
  "visibility": "private",
  "account\_data": \[
    \{
      "type": "m.tag",
      "content": \{
        "tags": \{
          "work": \{
            "order": "1"
          \}
        \}
      \}
    \}
  \]
\}

**Status code 403:**

You aren't a member of the room and weren't previously a member of the room.

## [9.6   Sending events to a room](https://matrix.org/docs/spec/client_server/r0.6.1#id269)

### [9.6.1   PUT /\_matrix/client/r0/rooms/\{roomId\}/state/\{eventType\}/\{stateKey\}](https://matrix.org/docs/spec/client_server/r0.6.1#id270)

<!-- For backwards compatibility with older links... -->

State events can be sent using this endpoint. These events will be overwritten if \<room id>, \<event type> and \<state key> all match.

Requests to this endpoint **cannot use transaction IDs** like other PUT paths because they cannot be differentiated from the state\_key. Furthermore, POST is unsupported on state paths.

The body of the request should be the content object of the event; the fields in this object will vary depending on the type of event. See [Room Events](https://matrix.org/docs/spec/client_server/r0.6.1#room-events) for the m. event specification.

If the event type being sent is m.room.canonical\_alias servers SHOULD ensure that any new aliases being listed in the event are valid per their grammar/syntax and that they point to the room ID where the state event is to be sent. Servers do not validate aliases which are being removed or are already present in the state event.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to set the state in |
| eventType | string | **Required.** The type of event to send. |
| stateKey | string | **Required.** The state\_key for the state to send. Defaults to the empty string. When an empty string, the trailing slash on this endpoint is optional. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| event\_id | string | **Required.** A unique identifier for the event. |

Example request:

PUT /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/state/m.room.member/\%40alice\%3Aexample.com HTTP/1.1
Content-Type: application/json

\{
  "membership": "join",
  "avatar\_url": "mxc://localhost/SEsfnsuifSDFSSEF",
  "displayname": "Alice Margatroid"
\}

Responses:

**Status code 200:**

An ID for the sent event.

Example

\{
  "event\_id": "\$YUwRidLecu:example.com"
\}

**Status code 400:**

The sender's request is malformed.

Some example error codes include:

* M\_INVALID\_PARAMETER: One or more aliases within the m.room.canonical\_alias event have invalid syntax.
* M\_BAD\_ALIAS: One or more aliases within the m.room.canonical\_alias event do not point to the room ID for which the state event is to be sent to.

Example

\{
  "errcode": "M\_BAD\_ALIAS",
  "error": "The alias '#hello:example.org' does not point to this room."
\}

**Status code 403:**

The sender doesn't have permission to send the event into the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You do not have permission to send the event."
\}

**Examples**

Valid requests look like:

PUT /rooms/\!roomid:domain/state/m.example.event
\{ "key" : "without a state key" \}

PUT /rooms/\!roomid:domain/state/m.another.example.event/foo
\{ "key" : "with 'foo' as the state key" \}

In contrast, these requests are invalid:

POST /rooms/\!roomid:domain/state/m.example.event/
\{ "key" : "cannot use POST here" \}

PUT /rooms/\!roomid:domain/state/m.another.example.event/foo/11
\{ "key" : "txnIds are not supported" \}

Care should be taken to avoid setting the wrong state key:

PUT /rooms/\!roomid:domain/state/m.another.example.event/11
\{ "key" : "with '11' as the state key, but was probably intended to be a txnId" \}

The state\_key is often used to store state about individual users, by using the user ID as the state\_key value. For example:

PUT /rooms/\!roomid:domain/state/m.favorite.animal.event/\%40my\_user\%3Aexample.org
\{ "animal" : "cat", "reason": "fluffy" \}

In some cases, there may be no need for a state\_key, so it can be omitted:

PUT /rooms/\!roomid:domain/state/m.room.bgd.color
\{ "color": "red", "hex": "#ff0000" \}

### [9.6.2   PUT /\_matrix/client/r0/rooms/\{roomId\}/send/\{eventType\}/\{txnId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id271)

This endpoint is used to send a message event to a room. Message events allow access to historical events and pagination, making them suited for "once-off" activity in a room.

The body of the request should be the content object of the event; the fields in this object will vary depending on the type of event. See [Room Events](https://matrix.org/docs/spec/client_server/r0.6.1#room-events) for the m. event specification.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room to send the event to. |
| eventType | string | **Required.** The type of event to send. |
| txnId | string | **Required.** The transaction ID for this event. Clients should generate an ID unique across requests with the same access token; it will be used by the server to ensure idempotency of requests. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| event\_id | string | **Required.** A unique identifier for the event. |

Example request:

PUT /\_matrix/client/r0/rooms/\%21636q39766251\%3Aexample.com/send/m.room.message/35 HTTP/1.1
Content-Type: application/json

\{
  "msgtype": "m.text",
  "body": "hello"
\}

Response:

**Status code 200:**

An ID for the sent event.

Example

\{
  "event\_id": "\$YUwRidLecu:example.com"
\}

## [9.7   Redactions](https://matrix.org/docs/spec/client_server/r0.6.1#id272)

Since events are extensible it is possible for malicious users and/or servers to add keys that are, for example offensive or illegal. Since some events cannot be simply deleted, e.g. membership events, we instead 'redact' events. This involves removing all keys from an event that are not required by the protocol. This stripped down event is thereafter returned anytime a client or remote server requests it. Redacting an event cannot be undone, allowing server owners to delete the offending content from the databases. Events that have been redacted include a redacted\_because key whose value is the event that caused it to be redacted, which may include a reason.

The exact algorithm to apply against an event is defined in the [room version specification](https://matrix.org/docs/spec/index.html#room-versions).

The server should add the event causing the redaction to the unsigned property of the redacted event, under the redacted\_because key. When a client receives a redaction event it should change the redacted event in the same way a server does.

Note

Redacted events can still affect the state of the room. When redacted, state events behave as though their properties were simply not specified, except those protected by the redaction algorithm. For example, a redacted join event will still result in the user being considered joined. Similarly, a redacted topic does not necessarily cause the topic to revert to what is was prior to the event \- it causes the topic to be removed from the room.

### [9.7.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id273)

#### [9.7.1.1   m.room.redaction](https://matrix.org/docs/spec/client_server/r0.6.1#id274)

_Message Event_

Events can be redacted by either room or server admins. Redacting an event means that all keys not required by the protocol are stripped off, allowing admins to remove offensive or illegal content that may have been attached to any event. This cannot be undone, allowing server owners to physically delete the offending data. There is also a concept of a moderator hiding a message event, which can be undone, but cannot be applied to state events. The event that has been redacted is specified in the redacts event level key.

| Content Key | Type | Description |
| --- | --- | --- |
| reason | string | The reason for the redaction, if any. |

Example:

\{
    "content": \{
        "reason": "Spamming"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "redacts": "\$fukweghifu23:localhost",
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.redaction",
    "unsigned": \{
        "age": 1234
    \}
\}

### [9.7.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id275)

#### [9.7.2.1   PUT /\_matrix/client/r0/rooms/\{roomId\}/redact/\{eventId\}/\{txnId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id276)

Strips all information out of an event which isn't critical to the integrity of the server-side representation of the room.

This cannot be undone.

Users may redact their own events, and any user with a power level greater than or equal to the redact power level of the room may redact events there.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room from which to redact the event. |
| eventId | string | **Required.** The ID of the event to redact |
| txnId | string | **Required.** The transaction ID for this event. Clients should generate a unique ID; it will be used by the server to ensure idempotency of requests. |
| _JSON body parameters_ |
| reason | string | The reason for the event being redacted. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| event\_id | string | A unique identifier for the event. |

Example request:

PUT /\_matrix/client/r0/rooms/\%21637q39766251\%3Aexample.com/redact/bai2b1i9\%3Amatrix.org/37 HTTP/1.1
Content-Type: application/json

\{
  "reason": "Indecent material"
\}

Response:

**Status code 200:**

An ID for the redaction event.

Example

\{
  "event\_id": "\$YUwQidLecu:example.com"
\}

# [10   Rooms](https://matrix.org/docs/spec/client_server/r0.6.1#id277)

## [10.1   Creation](https://matrix.org/docs/spec/client_server/r0.6.1#id278)

The homeserver will create an m.room.create event when a room is created, which serves as the root of the event graph for this room. This event also has a creator key which contains the user ID of the room creator. It will also generate several other events in order to manage permissions in this room. This includes:

* m.room.power\_levels : Sets the power levels of users and required power

  levels for various actions within the room such as sending events.
* m.room.join\_rules : Whether the room is "invite-only" or not.

See [Room Events](https://matrix.org/docs/spec/client_server/r0.6.1#room-events) for more information on these events. To create a room, a client has to use the following API.

### [10.1.1   POST /\_matrix/client/r0/createRoom](https://matrix.org/docs/spec/client_server/r0.6.1#id279)

Create a new room with various configuration options.

The server MUST apply the normal state resolution rules when creating the new room, including checking power levels for each event. It MUST apply the events implied by the request in the following order:

1.  The m.room.create event itself. Must be the first event in the room.
2.  An m.room.member event for the creator to join the room. This is needed so the remaining events can be sent.
3.  A default m.room.power\_levels event, giving the room creator \(and not other members\) permission to send state events. Overridden by the power\_level\_content\_override parameter.
4.  Events set by the preset. Currently these are the m.room.join\_rules, m.room.history\_visibility, and m.room.guest\_access state events.
5.  Events listed in initial\_state, in the order that they are listed.
6.  Events implied by name and topic \(m.room.name and m.room.topic state events\).
7.  Invite events implied by invite and invite\_3pid \(m.room.member with membership: invite and m.room.third\_party\_invite\).

The available presets do the following with respect to room state:

  
| Preset | join\_rules | history\_visibility | guest\_access | Other |
| --- | --- | --- | --- | --- |
| private\_chat | invite | shared | can\_join |   |
| trusted\_private\_chat | invite | shared | can\_join | All invitees are given the same power level as the room creator. |
| public\_chat | public | shared | forbidden |   |

The server will create a m.room.create event in the room with the requesting user as the creator, alongside other keys provided in the creation\_content.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| visibility | enum | A public visibility indicates that the room will be shown in the published room list. A private visibility will hide the room from the published room list. Rooms default to private visibility if this key is not included. NB: This should not be confused with join\_rules which also uses the word public. One of: \["public", "private"\] |
| room\_alias\_name | string | 
The desired room alias **local part**. If this is included, a room alias will be created and mapped to the newly created room. The alias will belong on the _same_ homeserver which created the room. For example, if this was set to "foo" and sent to the homeserver "example.com" the complete room alias would be #foo:example.com.

The complete room alias will become the canonical alias for the room.

 |
| name | string | If this is included, an m.room.name event will be sent into the room to indicate the name of the room. See Room Events for more information on m.room.name. |
| topic | string | If this is included, an m.room.topic event will be sent into the room to indicate the topic for the room. See Room Events for more information on m.room.topic. |
| invite | \[string\] | A list of user IDs to invite to the room. This will tell the server to invite everyone in the list to the newly created room. |
| invite\_3pid | \[Invite3pid\] | A list of objects representing third party IDs to invite into the room. |
| room\_version | string | The room version to set for the room. If not provided, the homeserver is to use its configured default. If provided, the homeserver will return a 400 error with the errcode M\_UNSUPPORTED\_ROOM\_VERSION if it does not support the room version. |
| creation\_content | CreationContent | Extra keys, such as m.federate, to be added to the content of the [m.room.create](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-create) event. The server will clobber the following keys: creator, room\_version. Future versions of the specification may allow the server to clobber other keys. |
| initial\_state | \[StateEvent\] | 

A list of state events to set in the new room. This allows the user to override the default state events set in the new room. The expected format of the state events are an object with type, state\_key and content keys set.

Takes precedence over events set by preset, but gets overriden by name and topic keys.

 |
| preset | enum | 

Convenience parameter for setting various default state events based on a preset.

If unspecified, the server should use the visibility to determine which preset to use. A visbility of public equates to a preset of public\_chat and private visibility equates to a preset of private\_chat. One of: \["private\_chat", "public\_chat", "trusted\_private\_chat"\]

 |
| is\_direct | boolean | This flag makes the server set the is\_direct flag on the m.room.member events sent to the users in invite and invite\_3pid. See [Direct Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#module-dm) for more information. |
| power\_level\_content\_override | Power Level Event Content | The power level content to override in the default power level event. This object is applied on top of the generated [m.room.power\_levels](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-power-levels) event content prior to it being sent to the room. Defaults to overriding nothing. |

Invite3pid
| Parameter | Type | Description |
| --- | --- | --- |
| id\_server | string | **Required.** The hostname+port of the identity server which should be used for third party identifier lookups. |
| id\_access\_token | string | **Required.** An access token previously registered with the identity server. Servers can treat this as optional to distinguish between r0.5-compatible clients and this specification version. |
| medium | string | **Required.** The kind of address being passed in the address field, for example email. |
| address | string | **Required.** The invitee's third party identifier. |

StateEvent
| Parameter | Type | Description |
| --- | --- | --- |
| type | string | **Required.** The type of event to send. |
| state\_key | string | The state\_key of the state event. Defaults to an empty string. |
| content | object | **Required.** The content of the event. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| room\_id | string | **Required.** The created room's ID. |

Example request:

POST /\_matrix/client/r0/createRoom HTTP/1.1
Content-Type: application/json

\{
  "preset": "public\_chat",
  "room\_alias\_name": "thepub",
  "name": "The Grand Duke Pub",
  "topic": "All about happy hour",
  "creation\_content": \{
    "m.federate": false
  \}
\}

Responses:

**Status code 200:**

Information about the newly created room.

Example

\{
  "room\_id": "\!sefiuhWgwghwWgh:example.com"
\}

**Status code 400:**

The request is invalid. A meaningful errcode and description error text will be returned. Example reasons for rejection include:

* The request body is malformed \(errcode set to M\_BAD\_JSON or M\_NOT\_JSON\).
* The room alias specified is already taken \(errcode set to M\_ROOM\_IN\_USE\).
* The initial state implied by the parameters to the request is invalid: for example, the user's power\_level is set below that necessary to set the room name \(errcode set to M\_INVALID\_ROOM\_STATE\).
* The homeserver doesn't support the requested room version, or one or more users being invited to the new room are residents of a homeserver which does not support the requested room version. The errcode will be M\_UNSUPPORTED\_ROOM\_VERSION in these cases.

Example

\{
  "errcode": "M\_UNKNOWN",
  "error": "An unknown error occurred"
\}

## [10.2   Room aliases](https://matrix.org/docs/spec/client_server/r0.6.1#id280)

Servers may host aliases for rooms with human-friendly names. Aliases take the form #friendlyname:server.name.

As room aliases are scoped to a particular homeserver domain name, it is likely that a homeserver will reject attempts to maintain aliases on other domain names. This specification does not provide a way for homeservers to send update requests to other servers. However, homeservers MUST handle GET requests to resolve aliases on other servers; they should do this using the federation API if necessary.

Rooms do not store a list of all aliases present on a room, though members of the room with relevant permissions may publish preferred aliases through the m.room.canonical\_alias state event. The aliases in the state event should point to the room ID they are published within, however room aliases can and do drift to other room IDs over time. Clients SHOULD NOT treat the aliases as accurate. They SHOULD be checked before they are used or shared with another user. If a room appears to have a room alias of #alias:example.com, this SHOULD be checked to make sure that the room's ID matches the room\_id returned from the request.

### [10.2.1   PUT /\_matrix/client/r0/directory/room/\{roomAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#id281)

Create a new mapping from room alias to room ID.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomAlias | string | **Required.** The room alias to set. |
| _JSON body parameters_ |
| room\_id | string | **Required.** The room ID to set. |

Example request:

PUT /\_matrix/client/r0/directory/room/\%23monkeys\%3Amatrix.org HTTP/1.1
Content-Type: application/json

\{
  "room\_id": "\!abnjk1jdasj98:capuchins.com"
\}

Responses:

**Status code 200:**

The mapping was created.

Example

\{\}

**Status code 409:**

A room alias with that name already exists.

Example

\{
  "errcode": "M\_UNKNOWN",
  "error": "Room alias #monkeys:matrix.org already exists."
\}

### [10.2.2   GET /\_matrix/client/r0/directory/room/\{roomAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#id282)

Requests that the server resolve a room alias to a room ID.

The server will use the federation API to resolve the alias if the domain part of the alias does not correspond to the server's own domain.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomAlias | string | **Required.** The room alias. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| room\_id | string | The room ID for this room alias. |
| servers | \[string\] | A list of servers that are aware of this room alias. |

Example request:

GET /\_matrix/client/r0/directory/room/\%23monkeys\%3Amatrix.org HTTP/1.1

Responses:

**Status code 200:**

The room ID and other information for this alias.

Example

\{
  "room\_id": "\!abnjk1jdasj98:capuchins.com",
  "servers": \[
    "capuchins.com",
    "matrix.org",
    "another.com"
  \]
\}

**Status code 404:**

There is no mapped room ID for this room alias.

Example

\{
  "errcode": "M\_NOT\_FOUND",
  "error": "Room alias #monkeys:matrix.org not found."
\}

### [10.2.3   DELETE /\_matrix/client/r0/directory/room/\{roomAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#id283)

Remove a mapping of room alias to room ID.

Servers may choose to implement additional access control checks here, for instance that room aliases can only be deleted by their creator or a server administrator.

Note

Servers may choose to update the alt\_aliases for the m.room.canonical\_alias state event in the room when an alias is removed. Servers which choose to update the canonical alias event are recommended to, in addition to their other relevant permission checks, delete the alias and return a successful response even if the user does not have permission to update the m.room.canonical\_alias event.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomAlias | string | **Required.** The room alias to remove. |

Example request:

DELETE /\_matrix/client/r0/directory/room/\%23monkeys\%3Amatrix.org HTTP/1.1

Responses:

**Status code 200:**

The mapping was deleted.

Example

\{\}

**Status code 404:**

There is no mapped room ID for this room alias.

Example

\{
  "errcode": "M\_NOT\_FOUND",
  "error": "Room alias #monkeys:example.org not found."
\}

### [10.2.4   GET /\_matrix/client/r0/rooms/\{roomId\}/aliases](https://matrix.org/docs/spec/client_server/r0.6.1#id284)

Get a list of aliases maintained by the local server for the given room.

This endpoint can be called by users who are in the room \(external users receive an M\_FORBIDDEN error response\). If the room's m.room.history\_visibility maps to world\_readable, any user can call this endpoint.

Servers may choose to implement additional access control checks here, such as allowing server administrators to view aliases regardless of membership.

Note

Clients are recommended not to display this list of aliases prominently as they are not curated, unlike those listed in the m.room.canonical\_alias state event.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room ID to find local aliases of. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| aliases | \[string\] | **Required.** The server's local aliases on the room. Can be empty. |

Example request:

GET /\_matrix/client/r0/rooms/\%21abc123\%3Aexample.org/aliases HTTP/1.1

Responses:

**Status code 200:**

The list of local aliases for the room.

Example

\{
  "aliases": \[
    "#somewhere:example.com",
    "#another:example.com",
    "#hat\_trick:example.com"
  \]
\}

**Status code 403:**

The user is not permitted to retrieve the list of local aliases for the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You are not a member of the room."
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

## [10.3   Permissions](https://matrix.org/docs/spec/client_server/r0.6.1#id285)

Note

This section is a work in progress.

Permissions for rooms are done via the concept of power levels \- to do any action in a room a user must have a suitable power level. Power levels are stored as state events in a given room. The power levels required for operations and the power levels for users are defined in m.room.power\_levels, where both a default and specific users' power levels can be set. By default all users have a power level of 0, other than the room creator whose power level defaults to 100. Users can grant other users increased power levels up to their own power level. For example, user A with a power level of 50 could increase the power level of user B to a maximum of level 50. Power levels for users are tracked per-room even if the user is not present in the room. The keys contained in m.room.power\_levels determine the levels required for certain operations such as kicking, banning and sending state events. See [m.room.power\_levels](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-power-levels) for more information.

Clients may wish to assign names to particular power levels. A suggested mapping is as follows: \- 0 User \- 50 Moderator \- 100 Admin

## [10.4   Room membership](https://matrix.org/docs/spec/client_server/r0.6.1#id286)

Users need to be a member of a room in order to send and receive events in that room. There are several states in which a user may be, in relation to a room:

* Unrelated \(the user cannot send or receive events in the room\)
* Invited \(the user has been invited to participate in the room, but is not yet participating\)
* Joined \(the user can send and receive events in the room\)
* Banned \(the user is not allowed to join the room\)

There is an exception to the requirement that a user join a room before sending events to it: users may send an m.room.member event to a room with content.membership set to leave to reject an invitation if they have currently been invited to a room but have not joined it.

Some rooms require that users be invited to it before they can join; others allow anyone to join. Whether a given room is an "invite-only" room is determined by the room config key m.room.join\_rules. It can have one of the following values:

public

This room is free for anyone to join without an invite.

invite

This room can only be joined if you were invited.

The allowable state transitions of membership are:

                                     /ban
                +------------------------------------------------------+
                |                                                      |
                |  +----------------+  +----------------+              |
                |  |    /leave      |  |                |              |
                |  |                v  v                |              |
  /invite    +--------+           +-------+             |              |
------------>| invite |\<----------| leave |----+        |              |
             +--------+  /invite  +-------+    |        |              |
               |                   |    \^      |        |              |
               |                   |    |      |        |              |
         /join |   +---------------+    |      |        |              |
               |   | /join if           |      |        |              |
               |   | join\_rules         |      | /ban   | /unban       |
               |   | public      /leave |      |        |              |
               v   v               or   |      |        |              |
             +------+            /kick  |      |        |              |
------------>| join |-------------------+      |        |              |
 /join       +------+                          v        |              |
 if             |                           +-----+     |              |
 join\_rules     +-------------------------->| ban |-----+              |
 public                   /ban              +-----+                    |
                                              \^ \^                      |
                                              | |                      |
----------------------------------------------+ +----------------------+
                /ban

### [10.4.1   GET /\_matrix/client/r0/joined\_rooms](https://matrix.org/docs/spec/client_server/r0.6.1#id287)

This API returns a list of the user's current rooms.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

No parameters

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| joined\_rooms | \[string\] | **Required.** The ID of each room in which the user has joined membership. |

Example request:

GET /\_matrix/client/r0/joined\_rooms HTTP/1.1

Response:

**Status code 200:**

A list of the rooms the user is in.

Example

\{
  "joined\_rooms": \[
    "\!foo:example.com"
  \]
\}

### [10.4.2   Joining rooms](https://matrix.org/docs/spec/client_server/r0.6.1#id288)

#### [10.4.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/invite](https://matrix.org/docs/spec/client_server/r0.6.1#id289)

_Note that there are two forms of this API, which are documented separately. This version of the API requires that the inviter knows the Matrix identifier of the invitee. The other is documented in the_ [third party invites section](https://matrix.org/docs/spec/client_server/r0.6.1#invite-by-third-party-id-endpoint).

This API invites a user to participate in a particular room. They do not start participating in the room until they actually join the room.

Only users currently in a particular room can invite other users to join that room.

If the user was invited to the room, the homeserver will append a m.room.member event to the room.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room identifier \(not alias\) to which to invite the user. |
| _JSON body parameters_ |
| user\_id | string | **Required.** The fully qualified user ID of the invitee. |

Example request:

POST /\_matrix/client/r0/rooms/\%21d41d8cd\%3Amatrix.org/invite  HTTP/1.1
Content-Type: application/json

\{
  "user\_id": "\@cheeky\_monkey:matrix.org"
\}

Responses:

**Status code 200:**

The user has been invited to join the room.

Example

\{\}

**Status code 400:**

The request is invalid. A meaningful errcode and description error text will be returned. Example reasons for rejection include:

* The request body is malformed \(errcode set to M\_BAD\_JSON or M\_NOT\_JSON\).
* One or more users being invited to the room are residents of a homeserver which does not support the requested room version. The errcode will be M\_UNSUPPORTED\_ROOM\_VERSION in these cases.

Example

\{
  "errcode": "M\_UNKNOWN",
  "error": "An unknown error occurred"
\}

**Status code 403:**

You do not have permission to invite the user to the room. A meaningful errcode and description error text will be returned. Example reasons for rejections are:

* The invitee has been banned from the room.
* The invitee is already a member of the room.
* The inviter is not currently in the room.
* The inviter's power level is insufficient to invite users to the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "\@cheeky\_monkey:matrix.org is banned from the room"
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

#### [10.4.2.2   POST /\_matrix/client/r0/rooms/\{roomId\}/join](https://matrix.org/docs/spec/client_server/r0.6.1#id290)

_Note that this API requires a room ID, not alias._ /join/\{roomIdOrAlias\} _exists if you have a room alias._

This API starts a user participating in a particular room, if that user is allowed to participate in that room. After this call, the client is allowed to see all current state events in the room, and all subsequent events associated with the room until the user leaves the room.

After a user has joined a room, the room will appear as an entry in the response of the [/initialSync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-initialsync) and [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) APIs.

If a third\_party\_signed was supplied, the homeserver must verify that it matches a pending m.room.third\_party\_invite event in the room, and perform key validity checking if required by the event.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room identifier \(not alias\) to join. |
| _JSON body parameters_ |
| third\_party\_signed | Third Party Signed | A signature of an m.third\_party\_invite token to prove that this user owns a third party identity which has been invited to the room. |

Third Party Signed
| Parameter | Type | Description |
| --- | --- | --- |
| sender | string | **Required.** The Matrix ID of the user who issued the invite. |
| mxid | string | **Required.** The Matrix ID of the invitee. |
| token | string | **Required.** The state key of the m.third\_party\_invite event. |
| signatures | Signatures | **Required.** A signatures object containing a signature of the entire signed object. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| room\_id | string | **Required.** The joined room ID. |

Example request:

POST /\_matrix/client/r0/rooms/\%21d41d8cd\%3Amatrix.org/join HTTP/1.1
Content-Type: application/json

\{
  "third\_party\_signed": \{
    "sender": "\@alice:example.org",
    "mxid": "\@bob:example.org",
    "token": "random8nonce",
    "signatures": \{
      "example.org": \{
        "ed25519:0": "some9signature"
      \}
    \}
  \}
\}

Responses:

**Status code 200:**

The room has been joined.

The joined room ID must be returned in the room\_id field.

Example

\{
  "room\_id": "\!d41d8cd:matrix.org"
\}

**Status code 403:**

You do not have permission to join the room. A meaningful errcode and description error text will be returned. Example reasons for rejection are:

* The room is invite-only and the user was not invited.
* The user has been banned from the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You are not invited to this room."
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

#### [10.4.2.3   POST /\_matrix/client/r0/join/\{roomIdOrAlias\}](https://matrix.org/docs/spec/client_server/r0.6.1#id291)

_Note that this API takes either a room ID or alias, unlike_ /room/\{roomId\}/join.

This API starts a user participating in a particular room, if that user is allowed to participate in that room. After this call, the client is allowed to see all current state events in the room, and all subsequent events associated with the room until the user leaves the room.

After a user has joined a room, the room will appear as an entry in the response of the [/initialSync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-initialsync) and [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) APIs.

If a third\_party\_signed was supplied, the homeserver must verify that it matches a pending m.room.third\_party\_invite event in the room, and perform key validity checking if required by the event.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomIdOrAlias | string | **Required.** The room identifier or alias to join. |
| _query parameters_ |
| server\_name | \[string\] | The servers to attempt to join the room through. One of the servers must be participating in the room. |
| _JSON body parameters_ |
| third\_party\_signed | Third Party Signed | A signature of an m.third\_party\_invite token to prove that this user owns a third party identity which has been invited to the room. |

Third Party Signed
| Parameter | Type | Description |
| --- | --- | --- |
| sender | string | **Required.** The Matrix ID of the user who issued the invite. |
| mxid | string | **Required.** The Matrix ID of the invitee. |
| token | string | **Required.** The state key of the m.third\_party\_invite event. |
| signatures | Signatures | **Required.** A signatures object containing a signature of the entire signed object. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| room\_id | string | **Required.** The joined room ID. |

Example request:

POST /\_matrix/client/r0/join/\%23monkeys\%3Amatrix.org\?server\_name=matrix.org\&server\_name=elsewhere.ca HTTP/1.1
Content-Type: application/json

\{
  "third\_party\_signed": \{
    "sender": "\@alice:example.org",
    "mxid": "\@bob:example.org",
    "token": "random8nonce",
    "signatures": \{
      "example.org": \{
        "ed25519:0": "some9signature"
      \}
    \}
  \}
\}

Responses:

**Status code 200:**

The room has been joined.

The joined room ID must be returned in the room\_id field.

Example

\{
  "room\_id": "\!d41d8cd:matrix.org"
\}

**Status code 403:**

You do not have permission to join the room. A meaningful errcode and description error text will be returned. Example reasons for rejection are:

* The room is invite-only and the user was not invited.
* The user has been banned from the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You are not invited to this room."
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [10.4.3   Leaving rooms](https://matrix.org/docs/spec/client_server/r0.6.1#id292)

A user can leave a room to stop receiving events for that room. A user must have been invited to or have joined the room before they are eligible to leave the room. Leaving a room to which the user has been invited rejects the invite. Once a user leaves a room, it will no longer appear in the response to the [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) API unless it is explicitly requested via a filter with the include\_leave field set to true.

Whether or not they actually joined the room, if the room is an "invite-only" room the user will need to be re-invited before they can re-join the room.

A user can also forget a room which they have left. Rooms which have been forgotten will never appear the response to the [/sync](https://matrix.org/docs/spec/client_server/r0.6.1#get-matrix-client-r0-sync) API, until the user re-joins or is re-invited.

A user may wish to force another user to leave a room. This can be done by 'kicking' the other user. To do so, the user performing the kick MUST have the required power level. Once a user has been kicked, the behaviour is the same as if they had left of their own accord. In particular, the user is free to re-join if the room is not "invite-only".

#### [10.4.3.1   POST /\_matrix/client/r0/rooms/\{roomId\}/leave](https://matrix.org/docs/spec/client_server/r0.6.1#id293)

This API stops a user participating in a particular room.

If the user was already in the room, they will no longer be able to see new events in the room. If the room requires an invite to join, they will need to be re-invited before they can re-join.

If the user was invited to the room, but had not joined, this call serves to reject the invite.

The user will still be allowed to retrieve history from the room which they were previously allowed to see.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room identifier to leave. |

Example request:

POST /\_matrix/client/r0/rooms/\%21nkl290a\%3Amatrix.org/leave HTTP/1.1

Responses:

**Status code 200:**

The room has been left.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

#### [10.4.3.2   POST /\_matrix/client/r0/rooms/\{roomId\}/forget](https://matrix.org/docs/spec/client_server/r0.6.1#id294)

This API stops a user remembering about a particular room.

In general, history is a first class citizen in Matrix. After this API is called, however, a user will no longer be able to retrieve history for this room. If all users on a homeserver forget a room, the room is eligible for deletion from that homeserver.

If the user is currently joined to the room, they must leave the room before calling this API.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room identifier to forget. |

Example request:

POST /\_matrix/client/r0/rooms/\%21au1ba7o\%3Amatrix.org/forget HTTP/1.1

Responses:

**Status code 200:**

The room has been forgotten.

Example

\{\}

**Status code 400:**

The user has not left the room

Example

\{
  "errcode": "M\_UNKNOWN",
  "error": "User \@example:matrix.org is in room \!au1ba7o:matrix.org"
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

#### [10.4.3.3   POST /\_matrix/client/r0/rooms/\{roomId\}/kick](https://matrix.org/docs/spec/client_server/r0.6.1#id295)

Kick a user from the room.

The caller must have the required power level in order to perform this operation.

Kicking a user adjusts the target member's membership state to be leave with an optional reason. Like with other membership changes, a user can directly adjust the target member's state by making a request to /rooms/\<room id>/state/m.room.member/\<user id>.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room identifier \(not alias\) from which the user should be kicked. |
| _JSON body parameters_ |
| user\_id | string | **Required.** The fully qualified user ID of the user being kicked. |
| reason | string | The reason the user has been kicked. This will be supplied as the reason on the target's updated [m.room.member](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-member) event. |

Example request:

POST /\_matrix/client/r0/rooms/\%21e42d8c\%3Amatrix.org/kick HTTP/1.1
Content-Type: application/json

\{
  "reason": "Telling unfunny jokes",
  "user\_id": "\@cheeky\_monkey:matrix.org"
\}

Responses:

**Status code 200:**

The user has been kicked from the room.

Example

\{\}

**Status code 403:**

You do not have permission to kick the user from the room. A meaningful errcode and description error text will be returned. Example reasons for rejections are:

* The kicker is not currently in the room.
* The kickee is not currently in the room.
* The kicker's power level is insufficient to kick users from the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You do not have a high enough power level to kick from this room."
\}

### [10.4.4   Banning users in a room](https://matrix.org/docs/spec/client_server/r0.6.1#id296)

A user may decide to ban another user in a room. 'Banning' forces the target user to leave the room and prevents them from re-joining the room. A banned user will not be treated as a joined user, and so will not be able to send or receive events in the room. In order to ban someone, the user performing the ban MUST have the required power level. To ban a user, a request should be made to [/rooms/\<room\_id>/ban](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-ban) with:

\{
  "user\_id": "\<user id to ban>"
  "reason": "string: \<reason for the ban>"
\}

Banning a user adjusts the banned member's membership state to ban. Like with other membership changes, a user can directly adjust the target member's state, by making a request to /rooms/\<room id>/state/m.room.member/\<user id>:

\{
  "membership": "ban"
\}

A user must be explicitly unbanned with a request to [/rooms/\<room\_id>/unban](https://matrix.org/docs/spec/client_server/r0.6.1#post-matrix-client-r0-rooms-roomid-unban) before they can re-join the room or be re-invited.

#### [10.4.4.1   POST /\_matrix/client/r0/rooms/\{roomId\}/ban](https://matrix.org/docs/spec/client_server/r0.6.1#id297)

Ban a user in the room. If the user is currently in the room, also kick them.

When a user is banned from a room, they may not join it or be invited to it until they are unbanned.

The caller must have the required power level in order to perform this operation.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room identifier \(not alias\) from which the user should be banned. |
| _JSON body parameters_ |
| user\_id | string | **Required.** The fully qualified user ID of the user being banned. |
| reason | string | The reason the user has been banned. This will be supplied as the reason on the target's updated [m.room.member](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-member) event. |

Example request:

POST /\_matrix/client/r0/rooms/\%21e42d8c\%3Amatrix.org/ban HTTP/1.1
Content-Type: application/json

\{
  "reason": "Telling unfunny jokes",
  "user\_id": "\@cheeky\_monkey:matrix.org"
\}

Responses:

**Status code 200:**

The user has been kicked and banned from the room.

Example

\{\}

**Status code 403:**

You do not have permission to ban the user from the room. A meaningful errcode and description error text will be returned. Example reasons for rejections are:

* The banner is not currently in the room.
* The banner's power level is insufficient to ban users from the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You do not have a high enough power level to ban from this room."
\}

#### [10.4.4.2   POST /\_matrix/client/r0/rooms/\{roomId\}/unban](https://matrix.org/docs/spec/client_server/r0.6.1#id298)

Unban a user from the room. This allows them to be invited to the room, and join if they would otherwise be allowed to join according to its join rules.

The caller must have the required power level in order to perform this operation.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room identifier \(not alias\) from which the user should be unbanned. |
| _JSON body parameters_ |
| user\_id | string | **Required.** The fully qualified user ID of the user being unbanned. |

Example request:

POST /\_matrix/client/r0/rooms/\%21e42d8c\%3Amatrix.org/unban HTTP/1.1
Content-Type: application/json

\{
  "user\_id": "\@cheeky\_monkey:matrix.org"
\}

Responses:

**Status code 200:**

The user has been unbanned from the room.

Example

\{\}

**Status code 403:**

You do not have permission to unban the user from the room. A meaningful errcode and description error text will be returned. Example reasons for rejections are:

* The unbanner's power level is insufficient to unban users from the room.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You do not have a high enough power level to unban from this room."
\}

## [10.5   Listing rooms](https://matrix.org/docs/spec/client_server/r0.6.1#id299)

### [10.5.1   GET /\_matrix/client/r0/directory/list/room/\{roomId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id300)

Gets the visibility of a given room on the server's public room directory.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room ID. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| visibility | enum | The visibility of the room in the directory. One of: \["private", "public"\] |

Example request:

GET /\_matrix/client/r0/directory/list/room/\%21curbf\%3Amatrix.org HTTP/1.1

Responses:

**Status code 200:**

The visibility of the room in the directory

Example

\{
  "visibility": "public"
\}

**Status code 404:**

The room is not known to the server

Example

\{
  "errcode": "M\_NOT\_FOUND",
  "error": "Room not found"
\}

### [10.5.2   PUT /\_matrix/client/r0/directory/list/room/\{roomId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id301)

Sets the visibility of a given room in the server's public room directory.

Servers may choose to implement additional access control checks here, for instance that room visibility can only be changed by the room creator or a server administrator.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room ID. |
| _JSON body parameters_ |
| visibility | enum | The new visibility setting for the room. Defaults to 'public'. One of: \["private", "public"\] |

Example request:

PUT /\_matrix/client/r0/directory/list/room/\%21curbf\%3Amatrix.org HTTP/1.1
Content-Type: application/json

\{
  "visibility": "public"
\}

Responses:

**Status code 200:**

The visibility was updated, or no change was needed.

Example

\{\}

**Status code 404:**

The room is not known to the server

Example

\{
  "errcode": "M\_NOT\_FOUND",
  "error": "Room not found"
\}

### [10.5.3   GET /\_matrix/client/r0/publicRooms](https://matrix.org/docs/spec/client_server/r0.6.1#id302)

Lists the public rooms on the server.

This API returns paginated responses. The rooms are ordered by the number of joined members, with the largest rooms first.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _query parameters_ |
| limit | integer | Limit the number of results returned. |
| since | string | A pagination token from a previous request, allowing clients to get the next \(or previous\) batch of rooms. The direction of pagination is specified solely by which token is supplied, rather than via an explicit flag. |
| server | string | The server to fetch the public room lists from. Defaults to the local server. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| chunk | \[PublicRoomsChunk\] | **Required.** A paginated chunk of public rooms. |
| next\_batch | string | A pagination token for the response. The absence of this token means there are no more results to fetch and the client should stop paginating. |
| prev\_batch | string | A pagination token that allows fetching previous results. The absence of this token means there are no results before this batch, i.e. this is the first batch. |
| total\_room\_count\_estimate | integer | An estimate on the total number of public rooms, if the server has an estimate. |

PublicRoomsChunk
| Parameter | Type | Description |
| --- | --- | --- |
| aliases | \[string\] | Aliases of the room. May be empty. |
| canonical\_alias | string | The canonical alias of the room, if any. |
| name | string | The name of the room, if any. |
| num\_joined\_members | integer | **Required.** The number of members joined to the room. |
| room\_id | string | **Required.** The ID of the room. |
| topic | string | The topic of the room, if any. |
| world\_readable | boolean | **Required.** Whether the room may be viewed by guest users without joining. |
| guest\_can\_join | boolean | **Required.** Whether guest users may join the room and participate in it. If they can, they will be subject to ordinary power level rules like any other user. |
| avatar\_url | string | The URL for the room's avatar, if one is set. |

Example request:

GET /\_matrix/client/r0/publicRooms HTTP/1.1

Response:

**Status code 200:**

A list of the rooms on the server.

Example

\{
  "chunk": \[
    \{
      "aliases": \[
        "#murrays:cheese.bar"
      \],
      "avatar\_url": "mxc://bleeker.street/CHEDDARandBRIE",
      "guest\_can\_join": false,
      "name": "CHEESE",
      "num\_joined\_members": 37,
      "room\_id": "\!ol19s:bleecker.street",
      "topic": "Tasty tasty cheese",
      "world\_readable": true
    \}
  \],
  "next\_batch": "p190q",
  "prev\_batch": "p1902",
  "total\_room\_count\_estimate": 115
\}

### [10.5.4   POST /\_matrix/client/r0/publicRooms](https://matrix.org/docs/spec/client_server/r0.6.1#id303)

Lists the public rooms on the server, with optional filter.

This API returns paginated responses. The rooms are ordered by the number of joined members, with the largest rooms first.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _query parameters_ |
| server | string | The server to fetch the public room lists from. Defaults to the local server. |
| _JSON body parameters_ |
| limit | integer | Limit the number of results returned. |
| since | string | A pagination token from a previous request, allowing clients to get the next \(or previous\) batch of rooms. The direction of pagination is specified solely by which token is supplied, rather than via an explicit flag. |
| filter | Filter | Filter to apply to the results. |
| include\_all\_networks | boolean | Whether or not to include all known networks/protocols from application services on the homeserver. Defaults to false. |
| third\_party\_instance\_id | string | The specific third party network/protocol to request from the homeserver. Can only be used if include\_all\_networks is false. |

Filter
| Parameter | Type | Description |
| --- | --- | --- |
| generic\_search\_term | string | A string to search for in the room metadata, e.g. name, topic, canonical alias etc. \(Optional\). |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| chunk | \[PublicRoomsChunk\] | **Required.** A paginated chunk of public rooms. |
| next\_batch | string | A pagination token for the response. The absence of this token means there are no more results to fetch and the client should stop paginating. |
| prev\_batch | string | A pagination token that allows fetching previous results. The absence of this token means there are no results before this batch, i.e. this is the first batch. |
| total\_room\_count\_estimate | integer | An estimate on the total number of public rooms, if the server has an estimate. |

PublicRoomsChunk
| Parameter | Type | Description |
| --- | --- | --- |
| aliases | \[string\] | Aliases of the room. May be empty. |
| canonical\_alias | string | The canonical alias of the room, if any. |
| name | string | The name of the room, if any. |
| num\_joined\_members | integer | **Required.** The number of members joined to the room. |
| room\_id | string | **Required.** The ID of the room. |
| topic | string | The topic of the room, if any. |
| world\_readable | boolean | **Required.** Whether the room may be viewed by guest users without joining. |
| guest\_can\_join | boolean | **Required.** Whether guest users may join the room and participate in it. If they can, they will be subject to ordinary power level rules like any other user. |
| avatar\_url | string | The URL for the room's avatar, if one is set. |

Example request:

POST /\_matrix/client/r0/publicRooms HTTP/1.1
Content-Type: application/json

\{
  "limit": 10,
  "filter": \{
    "generic\_search\_term": "foo"
  \},
  "include\_all\_networks": false,
  "third\_party\_instance\_id": "irc"
\}

Response:

**Status code 200:**

A list of the rooms on the server.

Example

\{
  "chunk": \[
    \{
      "aliases": \[
        "#murrays:cheese.bar"
      \],
      "avatar\_url": "mxc://bleeker.street/CHEDDARandBRIE",
      "guest\_can\_join": false,
      "name": "CHEESE",
      "num\_joined\_members": 37,
      "room\_id": "\!ol19s:bleecker.street",
      "topic": "Tasty tasty cheese",
      "world\_readable": true
    \}
  \],
  "next\_batch": "p190q",
  "prev\_batch": "p1902",
  "total\_room\_count\_estimate": 115
\}

# [11   User Data](https://matrix.org/docs/spec/client_server/r0.6.1#id304)

## [11.1   User Directory](https://matrix.org/docs/spec/client_server/r0.6.1#id305)

### [11.1.1   POST /\_matrix/client/r0/user\_directory/search](https://matrix.org/docs/spec/client_server/r0.6.1#id306)

Performs a search for users. The homeserver may determine which subset of users are searched, however the homeserver MUST at a minimum consider the users the requesting user shares a room with and those who reside in public rooms \(known to the homeserver\). The search MUST consider local users to the homeserver, and SHOULD query remote users as part of the search.

The search is performed case-insensitively on user IDs and display names preferably using a collation determined based upon the Accept-Language header provided in the request, if present.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _JSON body parameters_ |
| search\_term | string | **Required.** The term to search for |
| limit | integer | The maximum number of results to return. Defaults to 10. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| results | \[User\] | **Required.** Ordered by rank and then whether or not profile info is available. |
| limited | boolean | **Required.** Indicates if the result list has been truncated by the limit. |

User
| Parameter | Type | Description |
| --- | --- | --- |
| user\_id | string | **Required.** The user's matrix user ID. |
| display\_name | string | The display name of the user, if one exists. |
| avatar\_url | string | The avatar url, as an MXC, if one exists. |

Example request:

POST /\_matrix/client/r0/user\_directory/search HTTP/1.1
Content-Type: application/json

\{
  "search\_term": "foo",
  "limit": 10
\}

Responses:

**Status code 200:**

The results of the search.

Example

\{
  "results": \[
    \{
      "user\_id": "\@foo:bar.com",
      "display\_name": "Foo",
      "avatar\_url": "mxc://bar.com/foo"
    \}
  \],
  "limited": false
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

## [11.2   Profiles](https://matrix.org/docs/spec/client_server/r0.6.1#id307)

### [11.2.1   PUT /\_matrix/client/r0/profile/\{userId\}/displayname](https://matrix.org/docs/spec/client_server/r0.6.1#id308)

This API sets the given user's display name. You must have permission to set this user's display name, e.g. you need to have their access\_token.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user whose display name to set. |
| _JSON body parameters_ |
| displayname | string | The new display name for this user. |

Example request:

PUT /\_matrix/client/r0/profile/\%40alice\%3Aexample.com/displayname HTTP/1.1
Content-Type: application/json

\{
  "displayname": "Alice Margatroid"
\}

Responses:

**Status code 200:**

The display name was set.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [11.2.2   GET /\_matrix/client/r0/profile/\{userId\}/displayname](https://matrix.org/docs/spec/client_server/r0.6.1#id309)

Get the user's display name. This API may be used to fetch the user's own displayname or to query the name of other users; either locally or on remote homeservers.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user whose display name to get. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| displayname | string | The user's display name if they have set one, otherwise not present. |

Example request:

GET /\_matrix/client/r0/profile/\%40alice\%3Aexample.com/displayname HTTP/1.1

Responses:

**Status code 200:**

The display name for this user.

Example

\{
  "displayname": "Alice Margatroid"
\}

**Status code 404:**

There is no display name for this user or this user does not exist.

### [11.2.3   PUT /\_matrix/client/r0/profile/\{userId\}/avatar\_url](https://matrix.org/docs/spec/client_server/r0.6.1#id310)

This API sets the given user's avatar URL. You must have permission to set this user's avatar URL, e.g. you need to have their access\_token.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user whose avatar URL to set. |
| _JSON body parameters_ |
| avatar\_url | string | The new avatar URL for this user. |

Example request:

PUT /\_matrix/client/r0/profile/\%40alice\%3Aexample.com/avatar\_url HTTP/1.1
Content-Type: application/json

\{
  "avatar\_url": "mxc://matrix.org/wefh34uihSDRGhw34"
\}

Responses:

**Status code 200:**

The avatar URL was set.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [11.2.4   GET /\_matrix/client/r0/profile/\{userId\}/avatar\_url](https://matrix.org/docs/spec/client_server/r0.6.1#id311)

Get the user's avatar URL. This API may be used to fetch the user's own avatar URL or to query the URL of other users; either locally or on remote homeservers.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user whose avatar URL to get. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| avatar\_url | string | The user's avatar URL if they have set one, otherwise not present. |

Example request:

GET /\_matrix/client/r0/profile/\%40alice\%3Aexample.com/avatar\_url HTTP/1.1

Responses:

**Status code 200:**

The avatar URL for this user.

Example

\{
  "avatar\_url": "mxc://matrix.org/SDGdghriugerRg"
\}

**Status code 404:**

There is no avatar URL for this user or this user does not exist.

### [11.2.5   GET /\_matrix/client/r0/profile/\{userId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id312)

Get the combined profile information for this user. This API may be used to fetch the user's own profile information or other users; either locally or on remote homeservers. This API may return keys which are not limited to displayname or avatar\_url.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user whose profile information to get. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| avatar\_url | string | The user's avatar URL if they have set one, otherwise not present. |
| displayname | string | The user's display name if they have set one, otherwise not present. |

Example request:

GET /\_matrix/client/r0/profile/\%40alice\%3Aexample.com HTTP/1.1

Responses:

**Status code 200:**

The avatar URL for this user.

Example

\{
  "avatar\_url": "mxc://matrix.org/SDGdghriugerRg",
  "displayname": "Alice Margatroid"
\}

**Status code 404:**

There is no profile information for this user or this user does not exist.

### [11.2.6   Events on Change of Profile Information](https://matrix.org/docs/spec/client_server/r0.6.1#id313)

Because the profile display name and avatar information are likely to be used in many places of a client's display, changes to these fields cause an automatic propagation event to occur, informing likely-interested parties of the new values. This change is conveyed using two separate mechanisms:

* a m.room.member event \(with a join membership\) is sent to every room the user is a member of, to update the displayname and avatar\_url.
* a m.presence presence status update is sent, again containing the new values of the displayname and avatar\_url keys, in addition to the required presence key containing the current presence state of the user.

Both of these should be done automatically by the homeserver when a user successfully changes their display name or avatar URL fields.

Additionally, when homeservers emit room membership events for their own users, they should include the display name and avatar URL fields in these events so that clients already have these details to hand, and do not have to perform extra round trips to query it.

# [12   Security](https://matrix.org/docs/spec/client_server/r0.6.1#id314)

## [12.1   Rate limiting](https://matrix.org/docs/spec/client_server/r0.6.1#id315)

Homeservers SHOULD implement rate limiting to reduce the risk of being overloaded. If a request is refused due to rate limiting, it should return a standard error response of the form:

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "string",
  "retry\_after\_ms": integer \(optional\)
\}

The retry\_after\_ms key SHOULD be included to tell the client how long they have to wait in milliseconds before they can try again.

<!-- TODO-spec
- Surely we should recommend an algorithm for the rate limiting, rather than letting every
  homeserver come up with their own idea, causing totally unpredictable performance over
  federated rooms? --><!-- References --><!-- Links through the external API docs are below --><!-- ============================================= --><!-- Copyright 2016 OpenMarket Ltd --><!-- Copyright 2019 The Matrix.org Foundation C.I.C. --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

# [13   Modules](https://matrix.org/docs/spec/client_server/r0.6.1#id316)

Modules are parts of the Client-Server API which are not universal to all endpoints. Modules are strictly defined within this specification and should not be mistaken for experimental extensions or optional features. A compliant server implementation MUST support all modules and supporting specification \(unless the implementation only targets clients of certain profiles, in which case only the required modules for those feature profiles MUST be implemented\). A compliant client implementation MUST support all the required modules and supporting specification for the [Feature Profile](https://matrix.org/docs/spec/client_server/r0.6.1#feature-profiles) it targets.

<!-- Copyright 2016 OpenMarket Ltd --><!-- Copyright 2019 The Matrix.org Foundation C.I.C. --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.1   Feature Profiles](https://matrix.org/docs/spec/client_server/r0.6.1#id317)

Matrix supports many different kinds of clients: from embedded IoT devices to desktop clients. Not all clients can provide the same feature sets as other clients e.g. due to lack of physical hardware such as not having a screen. Clients can fall into one of several profiles and each profile contains a set of features that the client MUST support. This section details a set of "feature profiles". Clients are expected to implement a profile in its entirety in order for it to be classified as that profile.

### [13.1.1   Summary](https://matrix.org/docs/spec/client_server/r0.6.1#id318)

  
| Module / Profile | Web | Mobile | Desktop | CLI | Embedded |
| --- | --- | --- | --- | --- | --- |
| [Instant Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#module-im) | Required | Required | Required | Required | Optional |
| [Direct Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#module-dm) | Required | Required | Required | Required | Optional |
| [Mentions](https://matrix.org/docs/spec/client_server/r0.6.1#module-mentions) | Required | Required | Required | Optional | Optional |
| [Presence](https://matrix.org/docs/spec/client_server/r0.6.1#module-presence) | Required | Required | Required | Required | Optional |
| [Push Notifications](https://matrix.org/docs/spec/client_server/r0.6.1#module-push) | Optional | Required | Optional | Optional | Optional |
| [Receipts](https://matrix.org/docs/spec/client_server/r0.6.1#module-receipts) | Required | Required | Required | Required | Optional |
| [Fully read markers](https://matrix.org/docs/spec/client_server/r0.6.1#module-read-markers) | Optional | Optional | Optional | Optional | Optional |
| [Typing Notifications](https://matrix.org/docs/spec/client_server/r0.6.1#module-typing) | Required | Required | Required | Required | Optional |
| [VoIP](https://matrix.org/docs/spec/client_server/r0.6.1#module-voip) | Required | Required | Required | Optional | Optional |
| [Ignoring Users](https://matrix.org/docs/spec/client_server/r0.6.1#module-ignore-users) | Required | Required | Required | Optional | Optional |
| [Reporting Content](https://matrix.org/docs/spec/client_server/r0.6.1#module-report-content) | Optional | Optional | Optional | Optional | Optional |
| [Content Repository](https://matrix.org/docs/spec/client_server/r0.6.1#module-content) | Required | Required | Required | Optional | Optional |
| [Managing History Visibility](https://matrix.org/docs/spec/client_server/r0.6.1#module-history-visibility) | Required | Required | Required | Required | Optional |
| [Server Side Search](https://matrix.org/docs/spec/client_server/r0.6.1#module-search) | Optional | Optional | Optional | Optional | Optional |
| [Room Upgrades](https://matrix.org/docs/spec/client_server/r0.6.1#module-room-upgrades) | Required | Required | Required | Required | Optional |
| [Server Administration](https://matrix.org/docs/spec/client_server/r0.6.1#module-admin) | Optional | Optional | Optional | Optional | Optional |
| [Event Context](https://matrix.org/docs/spec/client_server/r0.6.1#module-event-context) | Optional | Optional | Optional | Optional | Optional |
| [Third Party Networks](https://matrix.org/docs/spec/client_server/r0.6.1#module-third-party-networks) | Optional | Optional | Optional | Optional | Optional |
| [Send-to-Device Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#module-to-device) | Optional | Optional | Optional | Optional | Optional |
| [Device Management](https://matrix.org/docs/spec/client_server/r0.6.1#module-device-management) | Optional | Optional | Optional | Optional | Optional |
| [End-to-End Encryption](https://matrix.org/docs/spec/client_server/r0.6.1#module-e2e) | Optional | Optional | Optional | Optional | Optional |
| [Guest Accounts](https://matrix.org/docs/spec/client_server/r0.6.1#module-guest-access) | Optional | Optional | Optional | Optional | Optional |
| [Room Previews](https://matrix.org/docs/spec/client_server/r0.6.1#module-room-previews) | Optional | Optional | Optional | Optional | Optional |
| [Client Config](https://matrix.org/docs/spec/client_server/r0.6.1#module-account-data) | Optional | Optional | Optional | Optional | Optional |
| [SSO Login](https://matrix.org/docs/spec/client_server/r0.6.1#module-sso-login) | Optional | Optional | Optional | Optional | Optional |
| [OpenID](https://matrix.org/docs/spec/client_server/r0.6.1#module-openid) | Optional | Optional | Optional | Optional | Optional |
| [Stickers](https://matrix.org/docs/spec/client_server/r0.6.1#module-stickers) | Optional | Optional | Optional | Optional | Optional |
| [Server ACLs](https://matrix.org/docs/spec/client_server/r0.6.1#module-server-acls) | Optional | Optional | Optional | Optional | Optional |
| [Server Notices](https://matrix.org/docs/spec/client_server/r0.6.1#server-notices) | Optional | Optional | Optional | Optional | Optional |
| [Moderation policies](https://matrix.org/docs/spec/client_server/r0.6.1#module-moderation-policies) | Optional | Optional | Optional | Optional | Optional |

_Please see each module for more details on what clients need to implement._

<!-- Server Notices already has a link elsewhere. -->

### [13.1.2   Clients](https://matrix.org/docs/spec/client_server/r0.6.1#id319)

#### [13.1.2.1   Stand-alone web \(Web\)](https://matrix.org/docs/spec/client_server/r0.6.1#id320)

This is a web page which heavily uses Matrix for communication. Single-page web apps would be classified as a stand-alone web client, as would multi-page web apps which use Matrix on nearly every page.

#### [13.1.2.2   Mobile \(Mobile\)](https://matrix.org/docs/spec/client_server/r0.6.1#id321)

This is a Matrix client specifically designed for consumption on mobile devices. This is typically a mobile app but need not be so provided the feature set can be reached \(e.g. if a mobile site could display push notifications it could be classified as a mobile client\).

#### [13.1.2.3   Desktop \(Desktop\)](https://matrix.org/docs/spec/client_server/r0.6.1#id322)

This is a native GUI application which can run in its own environment outside a browser.

#### [13.1.2.4   Command Line Interface \(CLI\)](https://matrix.org/docs/spec/client_server/r0.6.1#id323)

This is a client which is used via a text-based terminal.

#### [13.1.2.5   Embedded \(Embedded\)](https://matrix.org/docs/spec/client_server/r0.6.1#id324)

This is a client which is embedded into another application or an embedded device.

##### [13.1.2.5.1   Application](https://matrix.org/docs/spec/client_server/r0.6.1#id325)

This is a Matrix client which is embedded in another website, e.g. using iframes. These embedded clients are typically for a single purpose related to the website in question, and are not intended to be fully-fledged communication apps.

##### [13.1.2.5.2   Device](https://matrix.org/docs/spec/client_server/r0.6.1#id326)

This is a client which is typically running on an embedded device such as a kettle, fridge or car. These clients tend to perform a few operations and run in a resource constrained environment. Like embedded applications, they are not intended to be fully-fledged communication systems.

<!-- Copyright 2016 OpenMarket Ltd --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.2   Instant Messaging](https://matrix.org/docs/spec/client_server/r0.6.1#id327)

This module adds support for sending human-readable messages to a room. It also adds support for associating human-readable information with the room itself such as a room name and topic.

### [13.2.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id328)

#### [13.2.1.1   m.room.message](https://matrix.org/docs/spec/client_server/r0.6.1#id329)

_Message Event_

This event is used when sending messages in a room. Messages are not limited to be text. The msgtype key outlines the type of message, e.g. text, audio, image, video, etc. The body key is text and MUST be used with every kind of msgtype as a fallback mechanism for when a client cannot render a message. This allows clients to display _something_ even if it is just plain text. For more information on msgtypes, see [m.room.message msgtypes](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-message-msgtypes).

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** The textual representation of this message. |
| msgtype | string | **Required.** The type of message, e.g. m.image, m.text |

Examples:

\{
    "content": \{
        "body": "Bee Gees - Stayin' Alive",
        "info": \{
            "duration": 2140786,
            "mimetype": "audio/mpeg",
            "size": 1563685
        \},
        "msgtype": "m.audio",
        "url": "mxc://example.org/ffed755USFFxlgbQYZGtryd"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "body": "thinks this is an example emote",
        "format": "org.matrix.custom.html",
        "formatted\_body": "thinks \<b>this\</b> is an example emote",
        "msgtype": "m.emote"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "body": "something-important.doc",
        "filename": "something-important.doc",
        "info": \{
            "mimetype": "application/msword",
            "size": 46144
        \},
        "msgtype": "m.file",
        "url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "body": "filename.jpg",
        "info": \{
            "h": 398,
            "mimetype": "image/jpeg",
            "size": 31037,
            "w": 394
        \},
        "msgtype": "m.image",
        "url": "mxc://example.org/JWEIFJgwEIhweiWJE"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "body": "Big Ben, London, UK",
        "geo\_uri": "geo:51.5008,0.1247",
        "info": \{
            "thumbnail\_info": \{
                "h": 300,
                "mimetype": "image/jpeg",
                "size": 46144,
                "w": 300
            \},
            "thumbnail\_url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe"
        \},
        "msgtype": "m.location"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "body": "This is an example notice",
        "format": "org.matrix.custom.html",
        "formatted\_body": "This is an \<strong>example\</strong> notice",
        "msgtype": "m.notice"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "admin\_contact": "mailto:server.admin\@example.org",
        "body": "Human-readable message to explain the notice",
        "limit\_type": "monthly\_active\_user",
        "msgtype": "m.server\_notice",
        "server\_notice\_type": "m.server\_notice.usage\_limit\_reached"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "body": "This is an example text message",
        "format": "org.matrix.custom.html",
        "formatted\_body": "\<b>This is an example text message\</b>",
        "msgtype": "m.text"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

\{
    "content": \{
        "body": "Gangnam Style",
        "info": \{
            "duration": 2140786,
            "h": 320,
            "mimetype": "video/mp4",
            "size": 1563685,
            "thumbnail\_info": \{
                "h": 300,
                "mimetype": "image/jpeg",
                "size": 46144,
                "w": 300
            \},
            "thumbnail\_url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe",
            "w": 480
        \},
        "msgtype": "m.video",
        "url": "mxc://example.org/a526eYUSFFxlgbQYZmo442"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.2.1.2   m.room.message.feedback](https://matrix.org/docs/spec/client_server/r0.6.1#id330)

_Message Event_

**NB: Usage of this event is discouraged in favour of the** [receipts module](https://matrix.org/docs/spec/client_server/r0.6.1#module-receipts). **Most clients will not recognise this event.** Feedback events are events sent to acknowledge a message in some way. There are two supported acknowledgements: delivered \(sent when the event has been received\) and read \(sent when the event has been observed by the end-user\). The target\_event\_id should reference the m.room.message event being acknowledged.

| Content Key | Type | Description |
| --- | --- | --- |
| target\_event\_id | string | **Required.** The event that this feedback is related to. |
| type | enum | **Required.** The type of feedback. One of: \["delivered", "read"\] |

Example:

\{
    "content": \{
        "target\_event\_id": "\$WEIGFHFW:localhost",
        "type": "delivered"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message.feedback",
    "unsigned": \{
        "age": 1234
    \}
\}

Usage of this event is discouraged for several reasons:

* The number of feedback events will grow very quickly with the number of users in the room. This event provides no way to "batch" feedback, unlike the [receipts module](https://matrix.org/docs/spec/client_server/r0.6.1#module-receipts).
* Pairing feedback to messages gets complicated when paginating as feedback arrives before the message it is acknowledging.
* There are no guarantees that the client has seen the event ID being acknowledged.

#### [13.2.1.3   m.room.name](https://matrix.org/docs/spec/client_server/r0.6.1#id331)

_State Event_

state\_key: A zero-length string.

A room has an opaque room ID which is not human-friendly to read. A room alias is human-friendly, but not all rooms have room aliases. The room name is a human-friendly string designed to be displayed to the end-user. The room name is not unique, as multiple rooms can have the same room name set.

A room with an m.room.name event with an absent, null, or empty name field should be treated the same as a room with no m.room.name event.

An event of this type is automatically created when creating a room using /createRoom with the name key.

| Content Key | Type | Description |
| --- | --- | --- |
| name | string | **Required.** The name of the room. This MUST NOT exceed 255 bytes. |

Example:

\{
    "content": \{
        "name": "The room name"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.name",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.2.1.4   m.room.topic](https://matrix.org/docs/spec/client_server/r0.6.1#id332)

_State Event_

state\_key: A zero-length string.

A topic is a short message detailing what is currently being discussed in the room. It can also be used as a way to display extra information about the room, which may not be suitable for the room name. The room topic can also be set when creating a room using /createRoom with the topic key.

| Content Key | Type | Description |
| --- | --- | --- |
| topic | string | **Required.** The topic text. |

Example:

\{
    "content": \{
        "topic": "A room topic"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.topic",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.2.1.5   m.room.avatar](https://matrix.org/docs/spec/client_server/r0.6.1#id333)

_State Event_

state\_key: A zero-length string.

A picture that is associated with the room. This can be displayed alongside the room information.

| Content Key | Type | Description |
| --- | --- | --- |
| info | ImageInfo | Metadata about the image referred to in url. |
| url | string | **Required.** The URL to the image. |

ImageInfo
| ImageInfo Key | Type | Description |
| --- | --- | --- |
| h | integer | The intended display height of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| w | integer | The intended display width of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| mimetype | string | The mimetype of the image, e.g. image/jpeg. |
| size | integer | Size of the image in bytes. |
| thumbnail\_url | string | The URL \(typically [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri)\) to a thumbnail of the image. Only present if the thumbnail is unencrypted. |
| thumbnail\_file | EncryptedFile | Information on the encrypted thumbnail file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). Only present if the thumbnail is encrypted. |
| thumbnail\_info | ThumbnailInfo | Metadata about the image referred to in thumbnail\_url. |

ThumbnailInfo
| ThumbnailInfo Key | Type | Description |
| --- | --- | --- |
| h | integer | The intended display height of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| w | integer | The intended display width of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| mimetype | string | The mimetype of the image, e.g. image/jpeg. |
| size | integer | Size of the image in bytes. |

Example:

\{
    "content": \{
        "info": \{
            "h": 398,
            "mimetype": "image/jpeg",
            "size": 31037,
            "w": 394
        \},
        "url": "mxc://example.org/JWEIFJgwEIhweiWJE"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.avatar",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.2.1.6   m.room.pinned\_events](https://matrix.org/docs/spec/client_server/r0.6.1#id334)

_State Event_

state\_key: A zero-length string.

This event is used to "pin" particular events in a room for other participants to review later. The order of the pinned events is guaranteed and based upon the order supplied in the event. Clients should be aware that the current user may not be able to see some of the events pinned due to visibility settings in the room. Clients are responsible for determining if a particular event in the pinned list is displayable, and have the option to not display it if it cannot be pinned in the client.

| Content Key | Type | Description |
| --- | --- | --- |
| pinned | \[string\] | **Required.** An ordered list of event IDs to pin. |

Example:

\{
    "content": \{
        "pinned": \[
            "\$someevent:example.org"
        \]
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "state\_key": "",
    "type": "m.room.pinned\_events",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.2.1.7   m.room.message msgtypes](https://matrix.org/docs/spec/client_server/r0.6.1#id335)

Each [m.room.message](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-message) MUST have a msgtype key which identifies the type of message being sent. Each type has their own required and optional keys, as outlined below. If a client cannot display the given msgtype then it SHOULD display the fallback plain text body key instead.

Some message types support HTML in the event content that clients should prefer to display if available. Currently m.text, m.emote, and m.notice support an additional format parameter of org.matrix.custom.html. When this field is present, a formatted\_body with the HTML must be provided. The plain text version of the HTML should be provided in the body.

Clients should limit the HTML they render to avoid Cross-Site Scripting, HTML injection, and similar attacks. The strongly suggested set of HTML tags to permit, denying the use and rendering of anything else, is: font, del, h1, h2, h3, h4, h5, h6, blockquote, p, a, ul, ol, sup, sub, li, b, i, u, strong, em, strike, code, hr, br, div, table, thead, tbody, tr, th, td, caption, pre, span, img.

Not all attributes on those tags should be permitted as they may be avenues for other disruption attempts, such as adding onclick handlers or excessively large text. Clients should only permit the attributes listed for the tags below. Where data-mx-bg-color and data-mx-color are listed, clients should translate the value \(a 6-character hex color code\) to the appropriate CSS/attributes for the tag.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name"><tt class="docutils literal">font</tt>:</th><td class="field-body"><tt class="docutils literal"><span class="pre">data-mx-bg-color</span></tt>, <tt class="docutils literal"><span class="pre">data-mx-color</span></tt></td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">span</tt>:</th><td class="field-body"><tt class="docutils literal"><span class="pre">data-mx-bg-color</span></tt>, <tt class="docutils literal"><span class="pre">data-mx-color</span></tt></td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">a</tt>:</th><td class="field-body"><tt class="docutils literal">name</tt>, <tt class="docutils literal">target</tt>, <tt class="docutils literal">href</tt> (provided the value is not relative and has a scheme matching one of: <tt class="docutils literal">https</tt>, <tt class="docutils literal">http</tt>, <tt class="docutils literal">ftp</tt>, <tt class="docutils literal">mailto</tt>, <tt class="docutils literal">magnet</tt>)</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">img</tt>:</th><td class="field-body"><tt class="docutils literal">width</tt>, <tt class="docutils literal">height</tt>, <tt class="docutils literal">alt</tt>, <tt class="docutils literal">title</tt>, <tt class="docutils literal">src</tt> (provided it is a <a class="reference internal" href="https://matrix.org/docs/spec/client_server/r0.6.1#module-content">Matrix Content (MXC) URI</a>)</td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">ol</tt>:</th><td class="field-body"><tt class="docutils literal">start</tt></td></tr><tr class="field"><th class="field-name"><tt class="docutils literal">code</tt>:</th><td class="field-body"><tt class="docutils literal">class</tt> (only classes which start with <tt class="docutils literal">language-</tt> for syntax highlighting)</td></tr></tbody></table>

Additionally, web clients should ensure that _all_ a tags get a rel="noopener" to prevent the target page from referencing the client's tab/window.

Tags must not be nested more than 100 levels deep. Clients should only support the subset of tags they can render, falling back to other representations of the tags where possible. For example, a client may not be able to render tables correctly and instead could fall back to rendering tab-delimited text.

In addition to not rendering unsafe HTML, clients should not emit unsafe HTML in events. Likewise, clients should not generate HTML that is not needed, such as extra paragraph tags surrounding text due to Rich Text Editors. HTML included in events should otherwise be valid, such as having appropriate closing tags, appropriate attributes \(considering the custom ones defined in this specification\), and generally valid structure.

A special tag, mx-reply, may appear on rich replies \(described below\) and should be allowed if, and only if, the tag appears as the very first tag in the formatted\_body. The tag cannot be nested and cannot be located after another tag in the tree. Because the tag contains HTML, an mx-reply is expected to have a partner closing tag and should be treated similar to a div. Clients that support rich replies will end up stripping the tag and its contents and therefore may wish to exclude the tag entirely.

Note

A future iteration of the specification will support more powerful and extensible message formatting options, such as the proposal [MSC1225](https://github.com/matrix-org/matrix-doc/issues/1225).

##### [13.2.1.7.1   m.text](https://matrix.org/docs/spec/client_server/r0.6.1#id336)

This message is the most basic message and is used to represent text.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** The body of the message. |
| msgtype | enum | **Required.** Must be 'm.text'. |
| format | string | The format used in the formatted\_body. Currently only org.matrix.custom.html is supported. |
| formatted\_body | string | The formatted version of the body. This is required if format is specified. |

Example:

\{
    "content": \{
        "body": "This is an example text message",
        "format": "org.matrix.custom.html",
        "formatted\_body": "\<b>This is an example text message\</b>",
        "msgtype": "m.text"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

##### [13.2.1.7.2   m.emote](https://matrix.org/docs/spec/client_server/r0.6.1#id337)

This message is similar to m.text except that the sender is 'performing' the action contained in the body key, similar to /me in IRC. This message should be prefixed by the name of the sender. This message could also be represented in a different colour to distinguish it from regular m.text messages.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** The emote action to perform. |
| msgtype | enum | **Required.** Must be 'm.emote'. |
| format | string | The format used in the formatted\_body. Currently only org.matrix.custom.html is supported. |
| formatted\_body | string | The formatted version of the body. This is required if format is specified. |

Example:

\{
    "content": \{
        "body": "thinks this is an example emote",
        "format": "org.matrix.custom.html",
        "formatted\_body": "thinks \<b>this\</b> is an example emote",
        "msgtype": "m.emote"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

##### [13.2.1.7.3   m.notice](https://matrix.org/docs/spec/client_server/r0.6.1#id338)

The m.notice type is primarily intended for responses from automated clients. An m.notice message must be treated the same way as a regular m.text message with two exceptions. Firstly, clients should present m.notice messages to users in a distinct manner, and secondly, m.notice messages must never be automatically responded to. This helps to prevent infinite-loop situations where two automated clients continuously exchange messages.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** The notice text to send. |
| msgtype | enum | **Required.** Must be 'm.notice'. |
| format | string | The format used in the formatted\_body. Currently only org.matrix.custom.html is supported. |
| formatted\_body | string | The formatted version of the body. This is required if format is specified. |

Example:

\{
    "content": \{
        "body": "This is an example notice",
        "format": "org.matrix.custom.html",
        "formatted\_body": "This is an \<strong>example\</strong> notice",
        "msgtype": "m.notice"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

##### [13.2.1.7.4   m.image](https://matrix.org/docs/spec/client_server/r0.6.1#id339)

This message represents a single image and an optional thumbnail.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** A textual representation of the image. This could be the alt text of the image, the filename of the image, or some kind of content description for accessibility e.g. 'image attachment'. |
| info | ImageInfo | Metadata about the image referred to in url. |
| msgtype | enum | **Required.** Must be 'm.image'. |
| url | string | Required if the file is unencrypted. The URL \(typically [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri)\) to the image. |
| file | EncryptedFile | Required if the file is encrypted. Information on the encrypted file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). |

ImageInfo
| ImageInfo Key | Type | Description |
| --- | --- | --- |
| h | integer | The intended display height of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| w | integer | The intended display width of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| mimetype | string | The mimetype of the image, e.g. image/jpeg. |
| size | integer | Size of the image in bytes. |
| thumbnail\_url | string | The URL \(typically [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri)\) to a thumbnail of the image. Only present if the thumbnail is unencrypted. |
| thumbnail\_file | EncryptedFile | Information on the encrypted thumbnail file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). Only present if the thumbnail is encrypted. |
| thumbnail\_info | ThumbnailInfo | Metadata about the image referred to in thumbnail\_url. |

ThumbnailInfo
| ThumbnailInfo Key | Type | Description |
| --- | --- | --- |
| h | integer | The intended display height of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| w | integer | The intended display width of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| mimetype | string | The mimetype of the image, e.g. image/jpeg. |
| size | integer | Size of the image in bytes. |

Example:

\{
    "content": \{
        "body": "filename.jpg",
        "info": \{
            "h": 398,
            "mimetype": "image/jpeg",
            "size": 31037,
            "w": 394
        \},
        "msgtype": "m.image",
        "url": "mxc://example.org/JWEIFJgwEIhweiWJE"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

##### [13.2.1.7.5   m.file](https://matrix.org/docs/spec/client_server/r0.6.1#id340)

This message represents a generic file.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** A human-readable description of the file. This is recommended to be the filename of the original upload. |
| filename | string | The original filename of the uploaded file. |
| info | FileInfo | Information about the file referred to in url. |
| msgtype | enum | **Required.** Must be 'm.file'. |
| url | string | Required if the file is unencrypted. The URL \(typically [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri)\) to the file. |
| file | EncryptedFile | Required if the file is encrypted. Information on the encrypted file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). |

FileInfo
| FileInfo Key | Type | Description |
| --- | --- | --- |
| mimetype | string | The mimetype of the file e.g. application/msword. |
| size | integer | The size of the file in bytes. |
| thumbnail\_url | string | The URL to the thumbnail of the file. Only present if the thumbnail is unencrypted. |
| thumbnail\_file | EncryptedFile | Information on the encrypted thumbnail file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). Only present if the thumbnail is encrypted. |
| thumbnail\_info | ThumbnailInfo | Metadata about the image referred to in thumbnail\_url. |

ThumbnailInfo
| ThumbnailInfo Key | Type | Description |
| --- | --- | --- |
| h | integer | The intended display height of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| w | integer | The intended display width of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| mimetype | string | The mimetype of the image, e.g. image/jpeg. |
| size | integer | Size of the image in bytes. |

Example:

\{
    "content": \{
        "body": "something-important.doc",
        "filename": "something-important.doc",
        "info": \{
            "mimetype": "application/msword",
            "size": 46144
        \},
        "msgtype": "m.file",
        "url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

##### [13.2.1.7.6   m.audio](https://matrix.org/docs/spec/client_server/r0.6.1#id341)

This message represents a single audio clip.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** A description of the audio e.g. 'Bee Gees - Stayin' Alive', or some kind of content description for accessibility e.g. 'audio attachment'. |
| info | AudioInfo | Metadata for the audio clip referred to in url. |
| msgtype | enum | **Required.** Must be 'm.audio'. |
| url | string | Required if the file is unencrypted. The URL \(typically [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri)\) to the audio clip. |
| file | EncryptedFile | Required if the file is encrypted. Information on the encrypted file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). |

AudioInfo
| AudioInfo Key | Type | Description |
| --- | --- | --- |
| duration | integer | The duration of the audio in milliseconds. |
| mimetype | string | The mimetype of the audio e.g. audio/aac. |
| size | integer | The size of the audio clip in bytes. |

Example:

\{
    "content": \{
        "body": "Bee Gees - Stayin' Alive",
        "info": \{
            "duration": 2140786,
            "mimetype": "audio/mpeg",
            "size": 1563685
        \},
        "msgtype": "m.audio",
        "url": "mxc://example.org/ffed755USFFxlgbQYZGtryd"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

##### [13.2.1.7.7   m.location](https://matrix.org/docs/spec/client_server/r0.6.1#id342)

This message represents a real-world location.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** A description of the location e.g. 'Big Ben, London, UK', or some kind of content description for accessibility e.g. 'location attachment'. |
| geo\_uri | string | **Required.** A geo URI representing this location. |
| msgtype | enum | **Required.** Must be 'm.location'. |
| info | LocationInfo |   |

LocationInfo
| LocationInfo Key | Type | Description |
| --- | --- | --- |
| thumbnail\_url | string | The URL to the thumbnail of the file. Only present if the thumbnail is unencrypted. |
| thumbnail\_file | EncryptedFile | Information on the encrypted thumbnail file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). Only present if the thumbnail is encrypted. |
| thumbnail\_info | ThumbnailInfo | Metadata about the image referred to in thumbnail\_url. |

ThumbnailInfo
| ThumbnailInfo Key | Type | Description |
| --- | --- | --- |
| h | integer | The intended display height of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| w | integer | The intended display width of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| mimetype | string | The mimetype of the image, e.g. image/jpeg. |
| size | integer | Size of the image in bytes. |

Example:

\{
    "content": \{
        "body": "Big Ben, London, UK",
        "geo\_uri": "geo:51.5008,0.1247",
        "info": \{
            "thumbnail\_info": \{
                "h": 300,
                "mimetype": "image/jpeg",
                "size": 46144,
                "w": 300
            \},
            "thumbnail\_url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe"
        \},
        "msgtype": "m.location"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

##### [13.2.1.7.8   m.video](https://matrix.org/docs/spec/client_server/r0.6.1#id343)

This message represents a single video clip.

| Content Key | Type | Description |
| --- | --- | --- |
| body | string | **Required.** A description of the video e.g. 'Gangnam style', or some kind of content description for accessibility e.g. 'video attachment'. |
| info | VideoInfo | Metadata about the video clip referred to in url. |
| msgtype | enum | **Required.** Must be 'm.video'. |
| url | string | Required if the file is unencrypted. The URL \(typically [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri)\) to the video clip. |
| file | EncryptedFile | Required if the file is encrypted. Information on the encrypted file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). |

VideoInfo
| VideoInfo Key | Type | Description |
| --- | --- | --- |
| duration | integer | The duration of the video in milliseconds. |
| h | integer | The height of the video in pixels. |
| w | integer | The width of the video in pixels. |
| mimetype | string | The mimetype of the video e.g. video/mp4. |
| size | integer | The size of the video in bytes. |
| thumbnail\_url | string | The URL \(typically [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri)\) to an image thumbnail of the video clip. Only present if the thumbnail is unencrypted. |
| thumbnail\_file | EncryptedFile | Information on the encrypted thumbnail file, as specified in [End-to-end encryption](https://matrix.org/docs/spec/client_server/r0.6.1#encrypted-files). Only present if the thumbnail is encrypted. |
| thumbnail\_info | ThumbnailInfo | Metadata about the image referred to in thumbnail\_url. |

ThumbnailInfo
| ThumbnailInfo Key | Type | Description |
| --- | --- | --- |
| h | integer | The intended display height of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| w | integer | The intended display width of the image in pixels. This may differ from the intrinsic dimensions of the image file. |
| mimetype | string | The mimetype of the image, e.g. image/jpeg. |
| size | integer | Size of the image in bytes. |

Example:

\{
    "content": \{
        "body": "Gangnam Style",
        "info": \{
            "duration": 2140786,
            "h": 320,
            "mimetype": "video/mp4",
            "size": 1563685,
            "thumbnail\_info": \{
                "h": 300,
                "mimetype": "image/jpeg",
                "size": 46144,
                "w": 300
            \},
            "thumbnail\_url": "mxc://example.org/FHyPlCeYUSFFxlgbQYZmoEoe",
            "w": 480
        \},
        "msgtype": "m.video",
        "url": "mxc://example.org/a526eYUSFFxlgbQYZmo442"
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.room.message",
    "unsigned": \{
        "age": 1234
    \}
\}

### [13.2.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id344)

Clients SHOULD verify the structure of incoming events to ensure that the expected keys exist and that they are of the right type. Clients can discard malformed events or display a placeholder message to the user. Redacted m.room.message events MUST be removed from the client. This can either be replaced with placeholder text \(e.g. "\[REDACTED\]"\) or the redacted message can be removed entirely from the messages view.

Events which have attachments \(e.g. m.image, m.file\) SHOULD be uploaded using the [content repository module](https://matrix.org/docs/spec/client_server/r0.6.1#module-content) where available. The resulting mxc:// URI can then be used in the url key.

Clients MAY include a client generated thumbnail image for an attachment under a info.thumbnail\_url key. The thumbnail SHOULD also be a mxc:// URI. Clients displaying events with attachments can either use the client generated thumbnail or ask its homeserver to generate a thumbnail from the original attachment using the [content repository module](https://matrix.org/docs/spec/client_server/r0.6.1#module-content).

#### [13.2.2.1   Recommendations when sending messages](https://matrix.org/docs/spec/client_server/r0.6.1#id345)

In the event of send failure, clients SHOULD retry requests using an exponential-backoff algorithm for a certain amount of time T. It is recommended that T is no longer than 5 minutes. After this time, the client should stop retrying and mark the message as "unsent". Users should be able to manually resend unsent messages.

Users may type several messages at once and send them all in quick succession. Clients SHOULD preserve the order in which they were sent by the user. This means that clients should wait for the response to the previous request before sending the next request. This can lead to head-of-line blocking. In order to reduce the impact of head-of-line blocking, clients should use a queue per room rather than a global queue, as ordering is only relevant within a single room rather than between rooms.

#### [13.2.2.2   Local echo](https://matrix.org/docs/spec/client_server/r0.6.1#id346)

Messages SHOULD appear immediately in the message view when a user presses the "send" button. This should occur even if the message is still sending. This is referred to as "local echo". Clients SHOULD implement "local echo" of messages. Clients MAY display messages in a different format to indicate that the server has not processed the message. This format should be removed when the server responds.

Clients need to be able to match the message they are sending with the same message which they receive from the event stream. The echo of the same message from the event stream is referred to as "remote echo". Both echoes need to be identified as the same message in order to prevent duplicate messages being displayed. Ideally this pairing would occur transparently to the user: the UI would not flicker as it transitions from local to remote. Flickering can be reduced through clients making use of the transaction ID they used to send a particular event. The transaction ID used will be included in the event's unsigned data as transaction\_id when it arrives through the event stream.

Clients unable to make use of the transaction ID are likely to experience flickering when the remote echo arrives on the event stream _before_ the request to send the message completes. In that case the event arrives before the client has obtained an event ID, making it impossible to identify it as a remote echo. This results in the client displaying the message twice for some time \(depending on the server responsiveness\) before the original request to send the message completes. Once it completes, the client can take remedial actions to remove the duplicate event by looking for duplicate event IDs.

#### [13.2.2.3   Calculating the display name for a user](https://matrix.org/docs/spec/client_server/r0.6.1#id347)

Clients may wish to show the human-readable display name of a room member as part of a membership list, or when they send a message. However, different members may have conflicting display names. Display names MUST be disambiguated before showing them to the user, in order to prevent spoofing of other users.

To ensure this is done consistently across clients, clients SHOULD use the following algorithm to calculate a disambiguated display name for a given user:

1.  Inspect the m.room.member state event for the relevant user id.
2.  If the m.room.member state event has no displayname field, or if that field has a null value, use the raw user id as the display name. Otherwise:
3.  If the m.room.member event has a displayname which is unique among members of the room with membership: join or membership: invite, use the given displayname as the user-visible display name. Otherwise:
4.  The m.room.member event has a non-unique displayname. This should be disambiguated using the user id, for example "display name \(\@id:homeserver.org\)".<!-- TODO-spec
    what does it mean for a ``displayname`` to be 'unique'? Are we
    case-sensitive?  Do we care about homograph attacks? See
    https://matrix.org/jira/browse/SPEC-221. -->

Developers should take note of the following when implementing the above algorithm:

* The user-visible display name of one member can be affected by changes in the state of another member. For example, if \@user1:matrix.org is present in a room, with displayname: Alice, then when \@user2:example.com joins the room, also with displayname: Alice, _both_ users must be given disambiguated display names. Similarly, when one of the users then changes their display name, there is no longer a clash, and _both_ users can be given their chosen display name. Clients should be alert to this possibility and ensure that all affected users are correctly renamed.
* The display name of a room may also be affected by changes in the membership list. This is due to the room name sometimes being based on user display names \(see [Calculating the display name for a room](https://matrix.org/docs/spec/client_server/r0.6.1#calculating-the-display-name-for-a-room)\).
* If the entire membership list is searched for clashing display names, this leads to an O\(N\^2\) implementation for building the list of room members. This will be very inefficient for rooms with large numbers of members. It is recommended that client implementations maintain a hash table mapping from displayname to a list of room members using that name. Such a table can then be used for efficient calculation of whether disambiguation is needed.

#### [13.2.2.4   Displaying membership information with messages](https://matrix.org/docs/spec/client_server/r0.6.1#id348)

Clients may wish to show the display name and avatar URL of the room member who sent a message. This can be achieved by inspecting the m.room.member state event for that user ID \(see [Calculating the display name for a user](https://matrix.org/docs/spec/client_server/r0.6.1#calculating-the-display-name-for-a-user)\).

When a user paginates the message history, clients may wish to show the **historical** display name and avatar URL for a room member. This is possible because older m.room.member events are returned when paginating. This can be implemented efficiently by keeping two sets of room state: old and current. As new events arrive and/or the user paginates back in time, these two sets of state diverge from each other. New events update the current state and paginated events update the old state. When paginated events are processed sequentially, the old state represents the state of the room _at the time the event was sent_. This can then be used to set the historical display name and avatar URL.

#### [13.2.2.5   Calculating the display name for a room](https://matrix.org/docs/spec/client_server/r0.6.1#id349)

Clients may wish to show a human-readable name for a room. There are a number of possibilities for choosing a useful name. To ensure that rooms are named consistently across clients, clients SHOULD use the following algorithm to choose a name:

1.  If the room has an [m.room.name](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-name) state event with a non-empty name field, use the name given by that field.
2.  If the room has an [m.room.canonical\_alias](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-canonical-alias) state event with a valid alias field, use the alias given by that field as the name. Note that clients should avoid using alt\_aliases when calculating the room name.
3.  If none of the above conditions are met, a name should be composed based on the members of the room. Clients should consider [m.room.member](https://matrix.org/docs/spec/client_server/r0.6.1#m-room-member) events for users other than the logged-in user, as defined below.
    1.  If the number of m.heroes for the room are greater or equal to m.joined\_member\_count + m.invited\_member\_count - 1, then use the membership events for the heroes to calculate display names for the users \([disambiguating them if required](https://matrix.org/docs/spec/client_server/r0.6.1#calculating-the-display-name-for-a-user)\) and concatenating them. For example, the client may choose to show "Alice, Bob, and Charlie \(\@charlie:example.org\)" as the room name. The client may optionally limit the number of users it uses to generate a room name.
    2.  If there are fewer heroes than m.joined\_member\_count + m.invited\_member\_count - 1, and m.joined\_member\_count + m.invited\_member\_count is greater than 1, the client should use the heroes to calculate display names for the users \([disambiguating them if required](https://matrix.org/docs/spec/client_server/r0.6.1#calculating-the-display-name-for-a-user)\) and concatenating them alongside a count of the remaining users. For example, "Alice, Bob, and 1234 others".
    3.  If m.joined\_member\_count + m.invited\_member\_count is less than or equal to 1 \(indicating the member is alone\), the client should use the rules above to indicate that the room was empty. For example, "Empty Room \(was Alice\)", "Empty Room \(was Alice and 1234 others\)", or "Empty Room" if there are no heroes.

Clients SHOULD internationalise the room name to the user's language when using the m.heroes to calculate the name. Clients SHOULD use minimum 5 heroes to calculate room names where possible, but may use more or less to fit better with their user experience.

#### [13.2.2.6   Forming relationships between events](https://matrix.org/docs/spec/client_server/r0.6.1#id350)

In some cases, events may wish to reference other events. This could be to form a thread of messages for the user to follow along with, or to provide more context as to what a particular event is describing. Currently, the only kind of relation defined is a "rich reply" where a user may reference another message to create a thread-like conversation.

Relationships are defined under an m.relates\_to key in the event's content. If the event is of the type m.room.encrypted, the m.relates\_to key MUST NOT be covered by the encryption and instead be put alongside the encryption information held in the content.

##### [13.2.2.6.1   Rich replies](https://matrix.org/docs/spec/client_server/r0.6.1#id351)

Users may wish to reference another message when forming their own message, and clients may wish to better embed the referenced message for the user to have a better context for the conversation being had. This sort of embedding another message in a message is known as a "rich reply", or occasionally just a "reply".

A rich reply is formed through use of an m.relates\_to relation for m.in\_reply\_to where a single key, event\_id, is used to reference the event being replied to. The referenced event ID SHOULD belong to the same room where the reply is being sent. Clients should be cautious of the event ID belonging to another room, or being invalid entirely. Rich replies can only be constructed in the form of m.room.message events with a msgtype of m.text or m.notice. Due to the fallback requirements, rich replies cannot be constructed for types of m.emote, m.file, etc. Rich replies may reference any other m.room.message event, however. Rich replies may reference another event which also has a rich reply, infinitely.

An m.in\_reply\_to relationship looks like the following:

\{
  ...
  "type": "m.room.message",
  "content": \{
    "msgtype": "m.text",
    "body": "\<body including fallback>",
    "format": "org.matrix.custom.html",
    "formatted\_body": "\<HTML including fallback>",
    "m.relates\_to": \{
      "m.in\_reply\_to": \{
        "event\_id": "\$another:event.com"
      \}
    \}
  \}
\}

###### [13.2.2.6.1.1   Fallbacks and event representation](https://matrix.org/docs/spec/client_server/r0.6.1#id352)

Some clients may not have support for rich replies and therefore need a fallback to use instead. Clients that do not support rich replies should render the event as if rich replies were not special.

Clients that do support rich replies MUST provide the fallback format on replies, and MUST strip the fallback before rendering the reply. Rich replies MUST have a format of org.matrix.custom.html and therefore a formatted\_body alongside the body and appropriate msgtype. The specific fallback text is different for each msgtype, however the general format for the body is:

\> \<\@alice:example.org> This is the original body

This is where the reply goes

The formatted\_body should use the following template:

\<mx-reply\>
  \<blockquote\>
    \<a href\="https://matrix.to/#/\!somewhere:example.org/\$event:example.org"\>In reply to\</a\>
    \<a href\="https://matrix.to/#/\@alice:example.org"\>\@alice:example.org\</a\>
    \<br />
    \<\!-- This is where the related event's HTML would be. -->
  \</blockquote\>
\</mx-reply\>
This is where the reply goes.

If the related event does not have a formatted\_body, the event's body should be considered after encoding any HTML special characters. Note that the href in both of the anchors use a [matrix.to URI](https://matrix.org/docs/spec/appendices.html#matrix-to-navigation).

[13.2.2.6.1.1.1   Stripping the fallback](https://matrix.org/docs/spec/client_server/r0.6.1#id353)

Clients which support rich replies MUST strip the fallback from the event before rendering the event. This is because the text provided in the fallback cannot be trusted to be an accurate representation of the event. After removing the fallback, clients are recommended to represent the event referenced by m.in\_reply\_to similar to the fallback's representation, although clients do have creative freedom for their user interface. Clients should prefer the formatted\_body over the body, just like with other m.room.message events.

To strip the fallback on the body, the client should iterate over each line of the string, removing any lines that start with the fallback prefix \("> ", including the space, without quotes\) and stopping when a line is encountered without the prefix. This prefix is known as the "fallback prefix sequence".

To strip the fallback on the formatted\_body, the client should remove the entirety of the mx-reply tag.

[13.2.2.6.1.1.2   Fallback for m.text, m.notice, and unrecognised message types](https://matrix.org/docs/spec/client_server/r0.6.1#id354)

Using the prefix sequence, the first line of the related event's body should be prefixed with the user's ID, followed by each line being prefixed with the fallback prefix sequence. For example:

\> \<\@alice:example.org> This is the first line
> This is the second line

This is the reply

The formatted\_body uses the template defined earlier in this section.

[13.2.2.6.1.1.3   Fallback for m.emote](https://matrix.org/docs/spec/client_server/r0.6.1#id355)

Similar to the fallback for m.text, each line gets prefixed with the fallback prefix sequence. However an asterisk should be inserted before the user's ID, like so:

\> \* \<\@alice:example.org> feels like today is going to be a great day

This is the reply

The formatted\_body has a subtle difference for the template where the asterisk is also inserted ahead of the user's ID:

\<mx-reply\>
  \<blockquote\>
    \<a href\="https://matrix.to/#/\!somewhere:example.org/\$event:example.org"\>In reply to\</a\>
    \* \<a href\="https://matrix.to/#/\@alice:example.org"\>\@alice:example.org\</a\>
    \<br />
    \<\!-- This is where the related event's HTML would be. -->
  \</blockquote\>
\</mx-reply\>
This is where the reply goes.

[13.2.2.6.1.1.4   Fallback for m.image, m.video, m.audio, and m.file](https://matrix.org/docs/spec/client_server/r0.6.1#id356)

The related event's body would be a file name, which may not be very descriptive. The related event should additionally not have a format or formatted\_body in the content \- if the event does have a format and/or formatted\_body, those fields should be ignored. Because the filename alone may not be descriptive, the related event's body should be considered to be "sent a file." such that the output looks similar to the following:

\> \<\@alice:example.org> sent a file.

This is the reply

\<mx-reply\>
  \<blockquote\>
    \<a href\="https://matrix.to/#/\!somewhere:example.org/\$event:example.org"\>In reply to\</a\>
    \<a href\="https://matrix.to/#/\@alice:example.org"\>\@alice:example.org\</a\>
    \<br />
    sent a file.
  \</blockquote\>
\</mx-reply\>
This is where the reply goes.

For m.image, the text should be "sent an image.". For m.video, the text should be "sent a video.". For m.audio, the text should be "sent an audio file".

### [13.2.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id357)

Homeservers SHOULD reject m.room.message events which don't have a msgtype key, or which don't have a textual body key, with an HTTP status code of 400.

### [13.2.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id358)

Messages sent using this module are not encrypted, although end to end encryption is in development \(see [E2E module](https://matrix.org/docs/spec/client_server/r0.6.1#module-e2e)\).

Clients should sanitise **all displayed keys** for unsafe HTML to prevent Cross-Site Scripting \(XSS\) attacks. This includes room names and topics.

<!-- Copyright 2016 OpenMarket Ltd --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.3   Voice over IP](https://matrix.org/docs/spec/client_server/r0.6.1#id359)

This module outlines how two users in a room can set up a Voice over IP \(VoIP\) call to each other. Voice and video calls are built upon the WebRTC 1.0 standard. Call signalling is achieved by sending [message events](https://matrix.org/docs/spec/client_server/r0.6.1#sect-events) to the room. In this version of the spec, only two-party communication is supported \(e.g. between two peers, or between a peer and a multi-point conferencing unit\). This means that clients MUST only send call events to rooms with exactly two participants.

### [13.3.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id360)

#### [13.3.1.1   m.call.invite](https://matrix.org/docs/spec/client_server/r0.6.1#id361)

_Message Event_

This event is sent by the caller when they wish to establish a call.

| Content Key | Type | Description |
| --- | --- | --- |
| call\_id | string | **Required.** A unique identifier for the call. |
| offer | Offer | **Required.** The session description object |
| version | integer | **Required.** The version of the VoIP specification this message adheres to. This specification is version 0. |
| lifetime | integer | **Required.** The time in milliseconds that the invite is valid for. Once the invite age exceeds this value, clients should discard it. They should also no longer show the call as awaiting an answer in the UI. |

Offer
| Offer Key | Type | Description |
| --- | --- | --- |
| type | enum | **Required.** The type of session description. Must be 'offer'. |
| sdp | string | **Required.** The SDP text of the session description. |

Example:

\{
    "content": \{
        "call\_id": "12345",
        "lifetime": 60000,
        "offer": \{
            "sdp": "v=0\\r\\no=- 6584580628695956864 2 IN IP4 127.0.0.1\[...\]",
            "type": "offer"
        \},
        "version": 0
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.call.invite",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.3.1.2   m.call.candidates](https://matrix.org/docs/spec/client_server/r0.6.1#id362)

_Message Event_

This event is sent by callers after sending an invite and by the callee after answering. Its purpose is to give the other party additional ICE candidates to try using to communicate.

| Content Key | Type | Description |
| --- | --- | --- |
| call\_id | string | **Required.** The ID of the call this event relates to. |
| candidates | \[Candidate\] | **Required.** Array of objects describing the candidates. |
| version | integer | **Required.** The version of the VoIP specification this messages adheres to. This specification is version 0. |

Candidate
| Candidate Key | Type | Description |
| --- | --- | --- |
| sdpMid | string | **Required.** The SDP media type this candidate is intended for. |
| sdpMLineIndex | number | **Required.** The index of the SDP 'm' line this candidate is intended for. |
| candidate | string | **Required.** The SDP 'a' line of the candidate. |

Example:

\{
    "content": \{
        "call\_id": "12345",
        "candidates": \[
            \{
                "candidate": "candidate:863018703 1 udp 2122260223 10.9.64.156 43670 typ host generation 0",
                "sdpMLineIndex": 0,
                "sdpMid": "audio"
            \}
        \],
        "version": 0
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.call.candidates",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.3.1.3   m.call.answer](https://matrix.org/docs/spec/client_server/r0.6.1#id363)

_Message Event_

This event is sent by the callee when they wish to answer the call.

| Content Key | Type | Description |
| --- | --- | --- |
| call\_id | string | **Required.** The ID of the call this event relates to. |
| answer | Answer | **Required.** The session description object |
| version | number | **Required.** |

Answer
| Answer Key | Type | Description |
| --- | --- | --- |
| type | enum | **Required.** The type of session description. Must be 'answer'. |
| sdp | string | **Required.** The SDP text of the session description. |

Example:

\{
    "content": \{
        "answer": \{
            "sdp": "v=0\\r\\no=- 6584580628695956864 2 IN IP4 127.0.0.1\[...\]",
            "type": "answer"
        \},
        "call\_id": "12345",
        "lifetime": 60000,
        "version": 0
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.call.answer",
    "unsigned": \{
        "age": 1234
    \}
\}

#### [13.3.1.4   m.call.hangup](https://matrix.org/docs/spec/client_server/r0.6.1#id364)

_Message Event_

Sent by either party to signal their termination of the call. This can be sent either once the call has has been established or before to abort the call.

| Content Key | Type | Description |
| --- | --- | --- |
| call\_id | string | **Required.** The ID of the call this event relates to. |
| version | integer | **Required.** The version of the VoIP specification this message adheres to. This specification is version 0. |
| reason | enum | Optional error reason for the hangup. This should not be provided when the user naturally ends or rejects the call. When there was an error in the call negotiation, this should be ice\_failed for when ICE negotiation fails or invite\_timeout for when the other party did not answer in time. One of: \["ice\_failed", "invite\_timeout"\] |

Example:

\{
    "content": \{
        "call\_id": "12345",
        "version": 0
    \},
    "event\_id": "\$143273582443PhrSn:example.org",
    "origin\_server\_ts": 1432735824653,
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "sender": "\@example:example.org",
    "type": "m.call.hangup",
    "unsigned": \{
        "age": 1234
    \}
\}

### [13.3.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id365)

A call is set up with message events exchanged as follows:

  Caller                    Callee
\[Place Call\]
m.call.invite ----------->
m.call.candidate -------->
\[..candidates..\] -------->
                          \[Answers call\]
         \<--------------- m.call.answer
   \[Call is active and ongoing\]
         \<--------------- m.call.hangup

Or a rejected call:

  Caller                      Callee
m.call.invite ------------>
m.call.candidate --------->
\[..candidates..\] --------->
                           \[Rejects call\]
           \<-------------- m.call.hangup

Calls are negotiated according to the WebRTC specification.

#### [13.3.2.1   Glare](https://matrix.org/docs/spec/client_server/r0.6.1#id366)

"Glare" is a problem which occurs when two users call each other at roughly the same time. This results in the call failing to set up as there already is an incoming/outgoing call. A glare resolution algorithm can be used to determine which call to hangup and which call to answer. If both clients implement the same algorithm then they will both select the same call and the call will be successfully connected.

As calls are "placed" to rooms rather than users, the glare resolution algorithm outlined below is only considered for calls which are to the same room. The algorithm is as follows:

* If an m.call.invite to a room is received whilst the client is **preparing to send** an m.call.invite to the same room:
  * the client should cancel its outgoing call and instead automatically accept the incoming call on behalf of the user.
* If an m.call.invite to a room is received **after the client has sent** an m.call.invite to the same room and is waiting for a response:
  * the client should perform a lexicographical comparison of the call IDs of the two calls and use the _lesser_ of the two calls, aborting the greater. If the incoming call is the lesser, the client should accept this call on behalf of the user.

The call setup should appear seamless to the user as if they had simply placed a call and the other party had accepted. This means any media stream that had been setup for use on a call should be transferred and used for the call that replaces it.

### [13.3.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id367)

The homeserver MAY provide a TURN server which clients can use to contact the remote party. The following HTTP API endpoints will be used by clients in order to get information about the TURN server.

#### [13.3.3.1   GET /\_matrix/client/r0/voip/turnServer](https://matrix.org/docs/spec/client_server/r0.6.1#id368)

This API provides credentials for the client to use when initiating calls.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

No parameters

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| username | string | **Required.** The username to use. |
| password | string | **Required.** The password to use. |
| uris | \[string\] | **Required.** A list of TURN URIs |
| ttl | integer | **Required.** The time-to-live in seconds |

Example request:

GET /\_matrix/client/r0/voip/turnServer HTTP/1.1

Responses:

**Status code 200:**

The TURN server credentials.

Example

\{
  "username": "1443779631:\@user:example.com",
  "password": "JlKfBy1QwLrO20385QyAtEyIv0=",
  "uris": \[
    "turn:turn.example.com:3478\?transport=udp",
    "turn:10.20.30.40:3478\?transport=tcp",
    "turns:10.20.30.40:443\?transport=tcp"
  \],
  "ttl": 86400
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [13.3.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id369)

Calls should only be placed to rooms with one other user in them. If they are placed to group chat rooms it is possible that another user will intercept and answer the call.

<!-- Copyright 2016 OpenMarket Ltd --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.4   Typing Notifications](https://matrix.org/docs/spec/client_server/r0.6.1#id370)

Users may wish to be informed when another user is typing in a room. This can be achieved using typing notifications. These are ephemeral events scoped to a room\_id. This means they do not form part of the [Event Graph](https://matrix.org/docs/spec/client_server/index.html#event-graphs) but still have a room\_id key.

### [13.4.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id371)

#### [13.4.1.1   m.typing](https://matrix.org/docs/spec/client_server/r0.6.1#id372)

Informs the client of the list of users currently typing.

| Content Key | Type | Description |
| --- | --- | --- |
| user\_ids | \[string\] | **Required.** The list of user IDs typing in this room, if any. |

Example:

\{
    "content": \{
        "user\_ids": \[
            "\@alice:matrix.org",
            "\@bob:example.com"
        \]
    \},
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "type": "m.typing"
\}

### [13.4.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id373)

When a client receives an m.typing event, it MUST use the user ID list to **REPLACE** its knowledge of every user who is currently typing. The reason for this is that the server _does not remember_ users who are not currently typing as that list gets big quickly. The client should mark as not typing any user ID who is not in that list.

It is recommended that clients store a boolean indicating whether the user is typing or not. Whilst this value is true a timer should fire periodically every N seconds to send a typing HTTP request. The value of N is recommended to be no more than 20-30 seconds. This request should be re-sent by the client to continue informing the server the user is still typing. As subsequent requests will replace older requests, a safety margin of 5 seconds before the expected timeout runs out is recommended. When the user stops typing, the state change of the boolean to false should trigger another HTTP request to inform the server that the user has stopped typing.

#### [13.4.2.1   PUT /\_matrix/client/r0/rooms/\{roomId\}/typing/\{userId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id374)

This tells the server that the user is typing for the next N milliseconds where N is the value specified in the timeout key. Alternatively, if typing is false, it tells the server that the user has stopped typing.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user who has started to type. |
| roomId | string | **Required.** The room in which the user is typing. |
| _JSON body parameters_ |
| typing | boolean | **Required.** Whether the user is typing or not. If false, the timeout key can be omitted. |
| timeout | integer | The length of time in milliseconds to mark this user as typing. |

Example request:

PUT /\_matrix/client/r0/rooms/\%21wefh3sfukhs\%3Aexample.com/typing/\%40alice\%3Aexample.com HTTP/1.1
Content-Type: application/json

\{
  "typing": true,
  "timeout": 30000
\}

Responses:

**Status code 200:**

The new typing state was set.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [13.4.3   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id375)

Clients may not wish to inform everyone in a room that they are typing and instead only specific users in the room.

<!-- Copyright 2016 OpenMarket Ltd --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.5   Receipts](https://matrix.org/docs/spec/client_server/r0.6.1#id376)

This module adds in support for receipts. These receipts are a form of acknowledgement of an event. This module defines a single acknowledgement: m.read which indicates that the user has read up to a given event.

Sending a receipt for each event can result in sending large amounts of traffic to a homeserver. To prevent this from becoming a problem, receipts are implemented using "up to" markers. This marker indicates that the acknowledgement applies to all events "up to and including" the event specified. For example, marking an event as "read" would indicate that the user had read all events _up to_ the referenced event. See the [Receiving notifications](https://matrix.org/docs/spec/client_server/r0.6.1#receiving-notifications) section for more information on how read receipts affect notification counts.

### [13.5.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id377)

Each user\_id, receipt\_type pair must be associated with only a single event\_id.

#### [13.5.1.1   m.receipt](https://matrix.org/docs/spec/client_server/r0.6.1#id378)

Informs the client of new receipts.

| Content Key | Type | Description |
| --- | --- | --- |
| \$EVENT\_ID | Receipts | The mapping of event ID to a collection of receipts for this event ID. The event ID is the ID of the event being acknowledged and _not_ an ID for the receipt itself. |

Receipts
| Receipts Key | Type | Description |
| --- | --- | --- |
| m.read | Users | A collection of users who have sent m.read receipts for this event. |

Users
| Users Key | Type | Description |
| --- | --- | --- |
| \$USER\_ID | Receipt | The mapping of user ID to receipt. The user ID is the entity who sent this receipt. |

Receipt
| Receipt Key | Type | Description |
| --- | --- | --- |
| ts | number | The timestamp the receipt was sent at. |

Example:

\{
    "content": \{
        "\$1435641916114394fHBLK:matrix.org": \{
            "m.read": \{
                "\@rikj:jki.re": \{
                    "ts": 1436451550453
                \}
            \}
        \}
    \},
    "room\_id": "\!jEsUZKDJdhlrceRyVU:example.org",
    "type": "m.receipt"
\}

### [13.5.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id379)

In /sync, receipts are listed under the ephemeral array of events for a given room. New receipts that come down the event streams are deltas which update existing mappings. Clients should replace older receipt acknowledgements based on user\_id and receipt\_type pairs. For example:

Client receives m.receipt:
  user = \@alice:example.com
  receipt\_type = m.read
  event\_id = \$aaa:example.com

Client receives another m.receipt:
  user = \@alice:example.com
  receipt\_type = m.read
  event\_id = \$bbb:example.com

The client should replace the older acknowledgement for \$aaa:example.com with
this one for \$bbb:example.com

Clients should send read receipts when there is some certainty that the event in question has been **displayed** to the user. Simply receiving an event does not provide enough certainty that the user has seen the event. The user SHOULD need to _take some action_ such as viewing the room that the event was sent to or dismissing a notification in order for the event to count as "read". Clients SHOULD NOT send read receipts for events sent by their own user.

A client can update the markers for its user by interacting with the following HTTP APIs.

#### [13.5.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/receipt/\{receiptType\}/\{eventId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id380)

This API updates the marker for the given receipt type to the event ID specified.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room in which to send the event. |
| receiptType | enum | **Required.** The type of receipt to send. One of: \["m.read"\] |
| eventId | string | **Required.** The event ID to acknowledge up to. |

Example request:

POST /\_matrix/client/r0/rooms/\%21wefuh21ffskfuh345\%3Aexample.com/receipt/m.read/\%241924376522eioj\%3Aexample.com HTTP/1.1
Content-Type: application/json

\{\}

Responses:

**Status code 200:**

The receipt was sent.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [13.5.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id381)

For efficiency, receipts SHOULD be batched into one event per room before delivering them to clients.

Receipts are sent across federation as EDUs with type m.receipt. The format of the EDUs are:

\{
    \<room\_id>: \{
        \<receipt\_type>: \{
            \<user\_id>: \{ \<content> \}
        \},
        ...
    \},
    ...
\}

These are always sent as deltas to previously sent receipts. Currently only a single \<receipt\_type> should be used: m.read.

### [13.5.4   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id382)

As receipts are sent outside the context of the event graph, there are no integrity checks performed on the contents of m.receipt events.

<!-- Copyright 2018 New Vector Ltd --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.6   Fully read markers](https://matrix.org/docs/spec/client_server/r0.6.1#id383)

The history for a given room may be split into three sections: messages the user has read \(or indicated they aren't interested in them\), messages the user might have read some but not others, and messages the user hasn't seen yet. The "fully read marker" \(also known as a "read marker"\) marks the last event of the first section, whereas the user's read receipt marks the last event of the second section.

### [13.6.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id384)

The user's fully read marker is kept as an event in the room's [account data](https://matrix.org/docs/spec/client_server/r0.6.1#client-config). The event may be read to determine the user's current fully read marker location in the room, and just like other account data events the event will be pushed down the event stream when updated.

The fully read marker is kept under an m.fully\_read event. If the event does not exist on the user's account data, the fully read marker should be considered to be the user's read receipt location.

#### [13.6.1.1   m.fully\_read](https://matrix.org/docs/spec/client_server/r0.6.1#id385)

The current location of the user's read marker in a room. This event appears in the user's room account data for the room the marker is applicable for.

| Content Key | Type | Description |
| --- | --- | --- |
| event\_id | string | **Required.** The event the user's read marker is located at in the room. |

Example:

\{
    "content": \{
        "event\_id": "\$someplace:example.org"
    \},
    "room\_id": "\!somewhere:example.org",
    "type": "m.fully\_read"
\}

### [13.6.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id386)

The client cannot update fully read markers by directly modifying the m.fully\_read account data event. Instead, the client must make use of the read markers API to change the values.

The read markers API can additionally update the user's read receipt \(m.read\) location in the same operation as setting the fully read marker location. This is because read receipts and read markers are commonly updated at the same time, and therefore the client might wish to save an extra HTTP call. Providing an m.read location performs the same task as a request to /receipt/m.read/\$event:example.org.

#### [13.6.2.1   POST /\_matrix/client/r0/rooms/\{roomId\}/read\_markers](https://matrix.org/docs/spec/client_server/r0.6.1#id387)

Sets the position of the read marker for a given room, and optionally the read receipt's location.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| roomId | string | **Required.** The room ID to set the read marker in for the user. |
| _JSON body parameters_ |
| m.fully\_read | string | **Required.** The event ID the read marker should be located at. The event MUST belong to the room. |
| m.read | string | The event ID to set the read receipt location at. This is equivalent to calling /receipt/m.read/\$elsewhere:example.org and is provided here to save that extra call. |

Example request:

POST /\_matrix/client/r0/rooms/\%21somewhere\%3Aexample.org/read\_markers HTTP/1.1
Content-Type: application/json

\{
  "m.fully\_read": "\$somewhere:example.org",
  "m.read": "\$elsewhere:example.org"
\}

Responses:

**Status code 200:**

The read marker, and read receipt if provided, have been updated.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

### [13.6.3   Server behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id388)

The server MUST prevent clients from setting m.fully\_read directly in room account data. The server must additionally ensure that it treats the presence of m.read in the /read\_markers request the same as how it would for a request to /receipt/m.read/\$event:example.org.

Upon updating the m.fully\_read event due to a request to /read\_markers, the server MUST send the updated account data event through to the client via the event stream \(eg: /sync\), provided any applicable filters are also satisfied.

<!-- Copyright 2016 OpenMarket Ltd --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.7   Presence](https://matrix.org/docs/spec/client_server/r0.6.1#id389)

Each user has the concept of presence information. This encodes:

* Whether the user is currently online
* How recently the user was last active \(as seen by the server\)
* Whether a given client considers the user to be currently idle
* Arbitrary information about the user's current status \(e.g. "in a meeting"\).

This information is collated from both per-device \(online, idle, last\_active\) and per-user \(status\) data, aggregated by the user's homeserver and transmitted as an m.presence event. Presence events are sent to interested parties where users share a room membership.

User's presence state is represented by the presence key, which is an enum of one of the following:

* online : The default state when the user is connected to an event stream.
* unavailable : The user is not reachable at this time e.g. they are idle.
* offline : The user is not connected to an event stream or is explicitly suppressing their profile information from being sent.

### [13.7.1   Events](https://matrix.org/docs/spec/client_server/r0.6.1#id390)

#### [13.7.1.1   m.presence](https://matrix.org/docs/spec/client_server/r0.6.1#id391)

Informs the client of a user's presence state change.

| Content Key | Type | Description |
| --- | --- | --- |
| avatar\_url | string | The current avatar URL for this user, if any. |
| displayname | string | The current display name for this user, if any. |
| last\_active\_ago | number | The last time since this used performed some action, in milliseconds. |
| presence | enum | **Required.** The presence state for this user. One of: \["online", "offline", "unavailable"\] |
| currently\_active | boolean | Whether the user is currently active |
| status\_msg | string | An optional description to accompany the presence. |

Example:

\{
    "content": \{
        "avatar\_url": "mxc://localhost:wefuiwegh8742w",
        "currently\_active": false,
        "last\_active\_ago": 2478593,
        "presence": "online",
        "status\_msg": "Making cupcakes"
    \},
    "sender": "\@example:localhost",
    "type": "m.presence"
\}

### [13.7.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id392)

Clients can manually set/get their presence using the HTTP APIs listed below.

#### [13.7.2.1   PUT /\_matrix/client/r0/presence/\{userId\}/status](https://matrix.org/docs/spec/client_server/r0.6.1#id393)

This API sets the given user's presence state. When setting the status, the activity time is updated to reflect that activity; the client does not need to specify the last\_active\_ago field. You cannot set the presence state of another user.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user whose presence state to update. |
| _JSON body parameters_ |
| presence | enum | **Required.** The new presence state. One of: \["online", "offline", "unavailable"\] |
| status\_msg | string | The status message to attach to this state. |

Example request:

PUT /\_matrix/client/r0/presence/\%40alice\%3Aexample.com/status HTTP/1.1
Content-Type: application/json

\{
  "presence": "online",
  "status\_msg": "I am here."
\}

Responses:

**Status code 200:**

The new presence state was set.

Example

\{\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

#### [13.7.2.2   GET /\_matrix/client/r0/presence/\{userId\}/status](https://matrix.org/docs/spec/client_server/r0.6.1#id394)

Get the given user's presence state.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">No.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| userId | string | **Required.** The user whose presence state to get. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| presence | enum | **Required.** This user's presence. One of: \["online", "offline", "unavailable"\] |
| last\_active\_ago | integer | The length of time in milliseconds since an action was performed by this user. |
| status\_msg | string or null | The state message for this user if one was set. |
| currently\_active | boolean | Whether the user is currently active |

Example request:

GET /\_matrix/client/r0/presence/\%40alice\%3Aexample.com/status HTTP/1.1

Responses:

**Status code 200:**

The presence state for this user.

Example

\{
  "presence": "unavailable",
  "last\_active\_ago": 420845
\}

**Status code 403:**

You are not allowed to see this user's presence status.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "You are not allowed to see their presence"
\}

**Status code 404:**

There is no presence state for this user. This user may not exist or isn't exposing presence information to you.

Example

\{
  "errcode": "M\_UNKNOWN",
  "error": "An unknown error occurred"
\}

#### [13.7.2.3   Last active ago](https://matrix.org/docs/spec/client_server/r0.6.1#id395)

The server maintains a timestamp of the last time it saw a pro-active event from the user. A pro-active event may be sending a message to a room or changing presence state to online. This timestamp is presented via a key called last\_active\_ago which gives the relative number of milliseconds since the pro-active event.

To reduce the number of presence updates sent to clients the server may include a currently\_active boolean field when the presence state is online. When true, the server will not send further updates to the last active time until an update is sent to the client with either a\) currently\_active set to false or b\) a presence state other than online. During this period clients must consider the user to be currently active, irrespective of the last active time.

The last active time must be up to date whenever the server gives a presence event to the client. The currently\_active mechanism should purely be used by servers to stop sending continuous presence updates, as opposed to disabling last active tracking entirely. Thus clients can fetch up to date last active times by explicitly requesting the presence for a given user.

#### [13.7.2.4   Idle timeout](https://matrix.org/docs/spec/client_server/r0.6.1#id396)

The server will automatically set a user's presence to unavailable if their last active time was over a threshold value \(e.g. 5 minutes\). Clients can manually set a user's presence to unavailable. Any activity that bumps the last active time on any of the user's clients will cause the server to automatically set their presence to online.

### [13.7.3   Security considerations](https://matrix.org/docs/spec/client_server/r0.6.1#id397)

Presence information is shared with all users who share a room with the target user. In large public rooms this could be undesirable.

<!-- Copyright 2016 OpenMarket Ltd --><!-- Copyright 2019 The Matrix.org Foundation C.I.C. --><!--  --><!-- Licensed under the Apache License, Version 2.0 (the "License"); --><!-- you may not use this file except in compliance with the License. --><!-- You may obtain a copy of the License at --><!--  --><!-- http://www.apache.org/licenses/LICENSE-2.0 --><!--  --><!-- Unless required by applicable law or agreed to in writing, software --><!-- distributed under the License is distributed on an "AS IS" BASIS, --><!-- WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. --><!-- See the License for the specific language governing permissions and --><!-- limitations under the License. -->

## [13.8   Content repository](https://matrix.org/docs/spec/client_server/r0.6.1#id398)

The content repository \(or "media repository"\) allows users to upload files to their homeserver for later use. For example, files which the user wants to send to a room would be uploaded here, as would an avatar the user wants to use.

Uploads are POSTed to a resource on the user's local homeserver which returns a MXC URI which can later be used to GET the download. Content is downloaded from the recipient's local homeserver, which must first transfer the content from the origin homeserver using the same API \(unless the origin and destination homeservers are the same\).

When serving content, the server SHOULD provide a Content-Security-Policy header. The recommended policy is sandbox; default-src 'none'; script-src 'none'; plugin-types application/pdf; style-src 'unsafe-inline'; object-src 'self';.

### [13.8.1   Matrix Content \(MXC\) URIs](https://matrix.org/docs/spec/client_server/r0.6.1#id399)

Content locations are represented as Matrix Content \(MXC\) URIs. They look like:

mxc://\<server-name>/\<media-id>

\<server-name> : The name of the homeserver where this content originated, e.g. matrix.org
\<media-id> : An opaque ID which identifies the content.

### [13.8.2   Client behaviour](https://matrix.org/docs/spec/client_server/r0.6.1#id400)

Clients can upload and download content using the following HTTP APIs.

#### [13.8.2.1   POST /\_matrix/media/r0/upload](https://matrix.org/docs/spec/client_server/r0.6.1#id401)

Upload some content to the content repository.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">Yes.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _header parameters_ |
| Content-Type | string | The content type of the file being uploaded |
| _query parameters_ |
| filename | string | The name of the file being uploaded |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| content\_uri | string | **Required.** The [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri) to the uploaded content. |

Example request:

POST /\_matrix/media/r0/upload\?filename=War+and+Peace.pdf HTTP/1.1
Content-Type: Content-Type: application/pdf

\<bytes>

Responses:

**Status code 200:**

The [MXC URI](https://matrix.org/docs/spec/client_server/r0.6.1#mxc-uri) for the uploaded content.

Example

\{
  "content\_uri": "mxc://example.com/AQwafuaFswefuhsfAFAgsw"
\}

**Status code 403:**

The user does not have permission to upload the content. Some reasons for this error include:

* The server does not permit the file type.
* The user has reached a quota for uploaded content.

Example

\{
  "errcode": "M\_FORBIDDEN",
  "error": "Cannot upload this content"
\}

**Status code 413:**

The uploaded content is too large for the server.

Example

\{
  "errcode": "M\_TOO\_LARGE",
  "error": "Cannot upload files larger than 100mb"
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

#### [13.8.2.2   GET /\_matrix/media/r0/download/\{serverName\}/\{mediaId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id402)

Download content from the content repository.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| serverName | string | **Required.** The server name from the mxc:// URI \(the authoritory component\) |
| mediaId | string | **Required.** The media ID from the mxc:// URI \(the path component\) |
| _query parameters_ |
| allow\_remote | boolean | Indicates to the server that it should not attempt to fetch the media if it is deemed remote. This is to prevent routing loops where the server contacts itself. Defaults to true if not provided. |

Response headers:

| Parameter | Type | Description |
| --- | --- | --- |
| Content-Type | string | The content type of the file that was previously uploaded. |
| Content-Disposition | string | The name of the file that was previously uploaded, if set. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| \<body> | file | **Required.** The bytes for the uploaded file. |

Example request:

GET /\_matrix/media/r0/download/matrix.org/ascERGshawAWawugaAcauga\?allow\_remote=False HTTP/1.1

Responses:

**Status code 200:**

The content that was previously uploaded.

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

**Status code 502:**

The content is too large for the server to serve.

Example

\{
  "errcode": "M\_TOO\_LARGE",
  "error": "Content is too large to serve"
\}

#### [13.8.2.3   GET /\_matrix/media/r0/download/\{serverName\}/\{mediaId\}/\{fileName\}](https://matrix.org/docs/spec/client_server/r0.6.1#id403)

Download content from the content repository. This is the same as the download endpoint above, except permitting a desired file name.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| serverName | string | **Required.** The server name from the mxc:// URI \(the authoritory component\) |
| mediaId | string | **Required.** The media ID from the mxc:// URI \(the path component\) |
| fileName | string | **Required.** A filename to give in the Content- Disposition header. |
| _query parameters_ |
| allow\_remote | boolean | Indicates to the server that it should not attempt to fetch the media if it is deemed remote. This is to prevent routing loops where the server contacts itself. Defaults to true if not provided. |

Response headers:

| Parameter | Type | Description |
| --- | --- | --- |
| Content-Type | string | The content type of the file that was previously uploaded. |
| Content-Disposition | string | The fileName requested or the name of the file that was previously uploaded, if set. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| \<body> | file | **Required.** The bytes for the uploaded file. |

Example request:

GET /\_matrix/media/r0/download/matrix.org/ascERGshawAWawugaAcauga/filename.jpg\?allow\_remote=False HTTP/1.1

Responses:

**Status code 200:**

The content that was previously uploaded.

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

**Status code 502:**

The content is too large for the server to serve.

Example

\{
  "errcode": "M\_TOO\_LARGE",
  "error": "Content is too large to serve"
\}

#### [13.8.2.4   GET /\_matrix/media/r0/thumbnail/\{serverName\}/\{mediaId\}](https://matrix.org/docs/spec/client_server/r0.6.1#id404)

Download a thumbnail of content from the content repository. See the [thumbnailing](https://matrix.org/docs/spec/client_server/r0.6.1#thumbnails) section for more information.

<table class="docutils field-list" frame="void" rules="none"><colgroup><col class="field-name"> <col class="field-body"> </colgroup><tbody valign="top"><tr class="field"><th class="field-name">Rate-limited:</th><td class="field-body">Yes.</td></tr><tr class="field"><th class="field-name">Requires auth:</th><td class="field-body">No.</td></tr></tbody></table>

Request format:

| Parameter | Type | Description |
| --- | --- | --- |
| _path parameters_ |
| serverName | string | **Required.** The server name from the mxc:// URI \(the authoritory component\) |
| mediaId | string | **Required.** The media ID from the mxc:// URI \(the path component\) |
| _query parameters_ |
| width | integer | **Required.** The _desired_ width of the thumbnail. The actual thumbnail may be larger than the size specified. |
| height | integer | **Required.** The _desired_ height of the thumbnail. The actual thumbnail may be larger than the size specified. |
| method | enum | The desired resizing method. See the [thumbnailing](https://matrix.org/docs/spec/client_server/r0.6.1#thumbnails) section for more information. One of: \["crop", "scale"\] |
| allow\_remote | boolean | Indicates to the server that it should not attempt to fetch the media if it is deemed remote. This is to prevent routing loops where the server contacts itself. Defaults to true if not provided. |

Response headers:

| Parameter | Type | Description |
| --- | --- | --- |
| Content-Type | string | The content type of the thumbnail. |

Response format:

| Parameter | Type | Description |
| --- | --- | --- |
| \<body> | file | **Required.** The bytes for the thumbnail. |

Example request:

GET /\_matrix/media/r0/thumbnail/example.org/ascERGshawAWawugaAcauga\?width=64\&height=64\&method=scale\&allow\_remote=False HTTP/1.1

Responses:

**Status code 200:**

A thumbnail of the requested content.

**Status code 400:**

The request does not make sense to the server, or the server cannot thumbnail the content. For example, the client requested non-integer dimensions or asked for negatively-sized images.

Example

\{
  "errcode": "M\_UNKNOWN",
  "error": "Cannot generate thumbnails for the requested content"
\}

**Status code 413:**

The local content is too large for the server to thumbnail.

Example

\{
  "errcode": "M\_TOO\_LARGE",
  "error": "Content is too large to thumbnail"
\}

**Status code 429:**

This request was rate-limited.

Example

\{
  "errcode": "M\_LIMIT\_EXCEEDED",
  "error": "Too many requests",
  "retry\_after\_ms": 2000
\}

**Status code 502:**

The remote content is too large for the server to thumbnail.

Example

\{
  "errcode": "M\_TOO\_LARGE",
  "error": "Content is too large to thumbnail"
\}

#### [13.8.2.5   GET /\_matrix/media/r0/preview\_url](https://matrix.org/docs/spec/client_server/r0.6.1#id405)

Get information about a URL for the client. Typically this is called when a client sees a URL in a message and wants to render a preview for the user.

Note

Clients should consider avoiding this endpoint for URLs posted in encrypted rooms. Encrypted rooms often contain more sensitive information the users do not want to share with the homeserver, and this can mean that the U