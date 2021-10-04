A capability grants the application access to an app service provided by Apple. To use some app services, we must provision our app, adding a capability with Xcode’s project editor that configures the app service correctly for us. All capabilities are included in the provision profiles. Currently, we only have Keychain Sharing in the project.

## Keychain Sharing

Keychain Sharing enables apps to share keychain items with each other by adding the apps to an access group. This allows the application to read and write data from Keychain.

![Screen Shot 2021-10-01 at 5 38 41 PM](https://user-images.githubusercontent.com/45258998/135805343-d5025b2b-9e06-41ca-8ff2-3d335c045bfc.png)