**WIP**

The whole idea of the plugin version 2 was to make it easier to use. Here's a list of noticable changes

* _DeviceID, DeviceIDJoin, DeviceIDLeft_ are no more, they all are now under _DeviceId_. Whoever triggers an action is C2 is logged in _deviceId_
* _NicknameJoin, Nickname, ProfilePictureJoin, ProfilePicture, DeviceUID_ are no more and are replace by _GetNickname(deviceId)_, _GetProfilePicture(deviceId)_ and _GetUID(deviceId)_
* _OnMessageKey_ concept is removed and _OnMessage_ rules it all. You can check if the last message received contains more than 1 property by using the condition "Is multipart message". Lets take a simple exemple. Image our controller is sending the screen a message with "{message: "switchRules", data: "secondSet"}". This is how you can easily capture it:

![ex1](https://puu.sh/v1ejD.png)