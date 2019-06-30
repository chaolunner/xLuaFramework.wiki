Installing the Addressable Assets package
---

Requires Unity 2018.3 or later.

When Addressable Asset System release you can install it use `Package Manager` in the Window.

But when I use it, it's still in the preview stage. So you need to edit your `manifest.json` file at `[Project]/Packages/`.

And add a line `com.unity.addressables": "1.1.4-preview` in the `dependencies`. eg:

```
manifest.json
{
  "dependencies": {
    "com.unity.addressables": "1.1.4-preview"
  }
}
```

Then the Addressable Asset System will show in the Package Manager and you can use Package Manager Upgrade it to the newest.

[[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_package_manager.png]]

[[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_asset_management.png]]

How to do a local update test in the editor
---

Before we start, you need to know the basics about [Addressable Asset System](https://docs.unity3d.com/Packages/com.unity.addressables@1.1/manual/index.html)

- Add Editor Hosted Service

  Click `Add Service...` Button > Enter the Descriptive EventName > Click `Add` Button.

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_hosting_add_service.png]]

  Click `Enable Service` Toggle > Check Profile Variable find which Key's value is same as your IPv4 Address.

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_hosting.png]]

- Add Editor Hosted Profile to AddressableAssetSettings

  Click `+` Button > Enter the Profile Name > Change the `LocalBuildPath`, `LocalLoadPath`, `RemoteBuildPath` and `RemoteLoadPath` value eg:

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_add_profile.png]]

  `[PrivateIpAddress_1]` is the Hosting Global Profile Variable's Key which match your IPv4 Address. (You also can right click copy key)

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_copy_hosting_profile.png]]

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_editor_hosted.png]]

  Also if you want to `Content Update` be supported, you need to add ContentUpdateGroupSchema to your group and enable `Static addressable_build_player_content`

  Then you need to enable `Build Remote Catalog` Toggle in the `AddressableAssetSettings` and Set the `Remote Catalog Build Path` and `Remote Catalog Load Path` eg:

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_content_update_static.png]]

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_build_remote_catalog.png]]

- Test Local Update in the Editor

  Firstly, you need to switch Profile to `Editor Hosted` eg:

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_enable_editor_hosted.png]]

  Secondly, you need to switch Play Mode to `Packed Play Mode` eg:

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_packed_play_mode.png]]

  Thirdly, you need to add same assets to your group and build a player content eg:

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_build_player_content.png]]

  Finaly, run in the editor and test, here is the simplest test code:

  **Note: The assets in the Resources folder are not working properly**

  ```
  Addressables.GetDownloadSizeAsync("default").Completed += op =>
  {
    // Get the assets size whose label were set be default.
    Debug.Log("Download Size: " + op.Result);
  };

  // Download the assets whose label were set be default.
  Addressables.DownloadDependenciesAsync("default").Completed += op1 =>
  {
    if (op1.Status == AsyncOperationStatus.Succeeded)
    {
      // Load the asset by Asset Address (Entry Name).
      Addressables.LoadAssetAsync<GameObject>("Cube").Completed += op2 =>
      {
        // Instantiate the asset.
        GameObject.Instantiate(op2.Result);
      };
    }
  };
  ```
