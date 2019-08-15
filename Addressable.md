Installing the Addressable Assets package
---

Requires Unity 2018.3 or later.

- When Addressable Asset System release you can install it use **Package Manager** in the Window.

  But when I use it, it's still in the preview stage. So you need to edit your **manifest.json** file at `[Project]/Packages/`.

  And add a line `com.unity.addressables": "1.1.4-preview` in the **dependencies**.

  ```
  manifest.json
  {
    "dependencies": {
      "com.unity.addressables": "1.1.4-preview"
    }
  }
  ```

- Then the Addressable Asset System will show in the Package Manager and you can use Package Manager Upgrade it to the newest.

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_package_manager.png]]

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_asset_management.png]]

Local Data in StreamingAssets
---

Addressables needs some files at runtime to know how and what to load. Those files are generated when you

build Addressables data, and wind up in the StreamingAssets folder. This is a special folder in Unity that causes

all files in that folder to be included in the build. When you build content, we do not immediately put files into this

folder. Instead they are staged in the Library. When you build the player, we copy the requried files over, do the

build, then delete them. This is done so that a user can build data for multiple platforms, but only get the relevant

data included in their build.


In addition to the Addressables specific data, any groups that build their data for local use will also use the Library platform-specific staging location. To make sure this works, your build path should be set to a profile variable that starts with `[UnityEngine.AddressableAssets.Addressables.BuildPath]` and the load path should start with `{UnityEngine.AddressableAssets.Addressables.RuntimePath}`.

Content update workflow
---

Before we start, you need to know the basics about [Addressable Assets development](https://docs.unity3d.com/Packages/com.unity.addressables@1.1/manual/AddressableAssetsDevelopmentCycle.html)

- Prerequisites for **Prepare For Content Update** function to support

  - Enable **Build Remote Catalog** on the main **AddressableAssetSettings** object.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_build_remote_catalog.png]]

  - Assets in any StaticContent groups.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_content_update_static.png]]

- Prepare for Content Update

  - Modified your assets that add to your StaticContent groups, then in the **Addressable Assets** window, on the menu bar, click **Build**, then select **Prepare for Content Update**.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_prepare_for_content_update.png]]

  - In the **Build Data File** dialog, select the addressables_content_state.bin file which is probably in Assets/AddressableAssetsData.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_content_state.png]]

  - Check the assets that you modified and click **Apply Changes**.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_content_update_preview.png]]

  - You will find a new group **Content Update Group** creatd and all the modified assets in the StaticContent group were transferred to this group.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_content_update_group.png]]


- Build for Content Update

  - In the **Addressable Assets** window, on the menu bar, click **Build**, then select **Build for Content Update**.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_build_for_content_update.png]]

  - In the **Build Data File** dialog, select the build folder of an existing Player build. The build folder must contain an addressables_content_state.bin file.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_content_state.png]]

  - A new Content Update Bundle file will be created.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_content_update_bundle.png]]

- The difference between StaticContent and non-StaticContent

  ```
  Local_Static (the group that used local load path)
  - AssetA
  - AssetB
  - AssetC
  -----------------------
  Remote_Static (the group that used remote load path and ContentUpdateGroupSchema StaticContent enabled)
  - AssetL
  - AssetM
  - AssetN
  -----------------------
  Remote_NonStatic (the group that used remote load path and not add ContentUpdateGroupSchema or ContentUpdateGroupSchema StaticContent disabled)
  - AssetX
  - AssetY
  - AssetZ
  ```
  Next I modified one asset from each group (A, L, X) and run Prepare For Content Update.

  **Before running Prepare** we recommend branching your version control system. Prepare rearranges your groups in a way suited for updating content. It is recommended that you branch so that next time you ship a new player, you can return to your preferred content arrangement. The results in my local Addressable Settings are:
  ```
  Local_Static
  - AssetB
  - AssetC
  -----------------------
  Remote_Static
  - AssetM
  - AssetN
  -----------------------
  Remote_NonStatic
  - AssetX
  - AssetY
  - AssetZ
  -----------------------
  content_update_group (non-static)
  - AssetA
  - AssetL
  ```
  Every content update, you can switch to a specialized branch and merge the updated content into this branch, rename the content_update_group like Update1, Update2, Update3...

  Push the newly generated groups and bundles to the server, then you can go back to your development branch for the next update.

  The key, is that I build the above layout, but discard the build results for any static groups. As such, I end up with the following from my player's perspective:
  ```
  Local_Static   <-- already on device, as we can't change that
  - AssetA       <-- this version of AssetA is no longer referenced. It's stuck on their device as dead data.
  - AssetB
  - AssetC
  -----------------------
  Remote_Static  <-- This bundle is unchanged.  If it is not already cached on device,
                     it will be downloaded when M or N is requested
  - AssetL       <-- this version of AssetL is no longer referenced. It's stuck in this bundle as dead data.
  - AssetM
  - AssetN
  -----------------------
  Remote_NonStatic (old) <-- this could be deleted from the server, but if not will never be re-downloaded.  
                              If cached, it will leave the cache eventually (in-progress feature to
                              immediately remove automatically)
  - AssetX     <-- old version
  - AssetY
  - AssetZ
  -----------------------
  Remote_NonStatic (new) <-- new version distinguished on server by hash.   
  - AssetX     <-- new version
  - AssetY
  - AssetZ
  -----------------------
  content_update_group
  - AssetA
  - AssetL
  ```

  Here are the implications of the above:

  - Local: Any changed local assets will remain unused on the user's device forever.

  - Remote_NonStatic: If the user already cached a non-static bundle, they will require re-download of even the unchanged assets (AssetY and AssetZ). If they have not cached the bundles, then this is the ideal scenario (only downloading new_Remote_NonStatic)

  - Remote_Static: If the user has already cached the static remote bundle, then they only need to download the updated asset (AssetL, via content_update_group). This is the ideal in this case. If the user has not cached the group, then they will download both the new AssetL via content_update_group and the now-dead AssetL via un-touched Remote_Static. Regardless of initial cache state, at some point the user will have the dead AssetL on their device, cached indefinitely despite not being accessed.

  Which setup is better for your remote content depends on your specific scenario.

How to do a Local Update Test in the Editor
---

- Add Editor Hosted Service

  - Click **Add Service...** Button > Enter the Descriptive EventName > Click **Add** Button.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_hosting_add_service.png]]

  - Click **Enable Service** Toggle > Check Profile Variable find which Key's value is same as your IPv4 Address.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_hosting.png]]

- Add Editor Hosted Profile to AddressableAssetSettings

  - Click **+** Button > Enter the Profile Name > Change the LocalBuildPath, LocalLoadPath, RemoteBuildPath and RemoteLoadPath value.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_add_profile.png]]

  - **[PrivateIpAddress_1]** is the Hosting Global Profile Variable's Key which match your IPv4 Address. (You also can right click copy key)

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_copy_hosting_profile.png]]

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_editor_hosted.png]]

- Test Local Update in the Editor

  - You need to switch Profile to **Editor Hosted**.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_enable_editor_hosted.png]]

  - You need to switch Play Mode to **Packed Play Mode**.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_packed_play_mode.png]]

  - You need to add same assets to your group and build a player content.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_build_player_content.png]]

  - Run in the editor and test, here is the simplest test code:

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

Clean your Update
---

- Run the Clean All command.

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_clean_all.png]]

- Delete the `[Project]/ServerData/[BuildTarget]` folder.

  [[https://github.com/chaolunner/LuaFramework/wiki/images/addressable_remote_build_path.png]]

- Run the following code in the editor `Caching.ClearCache();`
