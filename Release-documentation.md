# How to release the app

### Create a release branch and increase the version number

- create a new release branch by using GitFlow with the name <next_version_number>
- increase the version number to <next_version_number> 
  - in https://github.com/Plant-for-the-Planet-org/treecounter-app/blob/develop/package.json for the JavaScript-Code 
  - in https://github.com/Plant-for-the-Planet-org/treecounter-app/blob/develop/android/app/build.gradle for the Android app - also increase the versionCode to the next number
  - in https://github.com/Plant-for-the-Planet-org/treecounter-app/blob/develop/ios/TreecounterApp/Info.plist for the iOS app - you can also increase the bundle version to the next number
- commit the increase of the version number with a suitable message

### License information
- Whenever new libraries (node modules) are used, maybe the license file should get an update. Generate an temporary list of licenses with `node_modules/license-checker/bin/license-checker  --production  --json > license.json` and then copy the license from that file to https://github.com/Plant-for-the-Planet-org/treecounter-app/blob/develop/app/components/AboutUs/LicenseInfo.json - currently only all licenses from modules loaded in the section `dependencies` of `package.json` are listed.

### Routing information
- Whenever the routing information for the API changes the files https://github.com/Plant-for-the-Planet-org/treecounter-platform/blob/develop/web/js/fos_js_routes.json in the treecounter-platform backend repository and the file https://github.com/Plant-for-the-Planet-org/treecounter-app/blob/develop/app/server/routes/fos_js_routes.json in the treecounter-app repository have to be synchronized.

### Release the Android app

- use Android Studio with the menu `Build->Generate Signed Bundle/APK` to generate signed APKs 
  - this results into five APK files for different architectures
  - we omit the universal APK and only upload the other four APK into Google Play Store Console as the universal binary would be marked as redundant by Google
- create a new Alpha, Beta or Production release in the Google Play Store console
  - upload the four APK mentioned above
  - add a release note
  - publish the release

### Release the iOS app

- Use menu `Product->Archive` to create a new archive for releasing the app
  - use the Organizer to distribute the app (method `iOS App Store`) to App Store Connect
  - wait for the build to be processed by Apple
- for TestFlight the processed build has to be activated by added a _declaration_ (TODO: how is the name?)
- for distribution a new version with <next_version_number> has to be created
  - choose the processed build for this version
  - add a release note
  - push the release into the review process with automatic release

### Release of the web client

- Merge the release branch into the master and default branch by using GitFlow. This should be done anyway after the release is completed.
- Optionally merge the default branch `develop` also into `stage`, `test` and `devel` to update all backends. 
- As Cloudflare is also caching the web client, the cache of Cloudflare has to be purged to distribute the new version to the users. 

### Source Maps
- Run the script `./upload-native-source-maps.sh` (in the app repository) to upload source maps to Bugsnag for the native client within the time the apps got processed in the App Stores.
- Source maps for the web client will be uploaded automatically within the CircleCI build of the master branch.
