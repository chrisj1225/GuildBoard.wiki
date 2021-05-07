## Organization for Frontend Components:
* `Root`
  * `App`
    * `ServerSideBar`
      * `DMButton`
      * `ServerIndex`
      * `ServerButton(s)`
      * `AddServerButton`
      * `ExploreServersButton`
    * [Main Component]
***
The following `routes` will be defined in the `App` Component and will render within the `[Main Component]`. The `ServerSideBar` will not be rendered for the `/`, `/login` or `/signup` routes.

## If user not logged in:
* `/`
  * `SplashContent`
  * `LogInButton`
  * `SignUpButton`
* `/login`
  * `LogInForm`
* `/signup`
  * `SignUpForm`

## If user is logged:
* `/server/:server_id/channel/:channel_id`
  * `ChannelSidebar`
    * `ChannelIndex`
      * `ChannelIndexItem`
  * `MainChatArea`
    * `MessageIndex`
    * `MessageForm`
  * `ServerMemberSidebar`
    * `UsersIndex`
      * `UsersIndexItem`
* `/direct_messages/:dm_id`
  * `DMSidebar`
  * `MainChatArea`
    * `MessageIndex`
    * `MessageForm`
* `/users/:user_id`
  * `UserInfo`
  * `EditUserForm`
  * `LogOutButton`

## Modals:
* Creating a new server
* Creating a new channel
* Log out confirmation
