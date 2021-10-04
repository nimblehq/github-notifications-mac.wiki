To setup Code Signing for `Debug` build configuration, follow the steps below:

1. Select the project file from Xcode's project navigator.
2. Select target **Github Notifications.**
3. Go to **Signing & Capabilities.**
4. Make sure **Automatically manage signing** is checked.
5. Select Nimble team:

<p align="center">
  <img width="574" alt="Screen Shot 2021-09-28 at 11 52 15 PM" src="https://user-images.githubusercontent.com/45258998/135807491-f5d867ee-6e45-4cae-8499-2542ea195ba7.png">
</p>

***

To setup Code Signing for `Release` build configuration, run the command below:

```bash
bundle exec fastlane sync_certificate
```