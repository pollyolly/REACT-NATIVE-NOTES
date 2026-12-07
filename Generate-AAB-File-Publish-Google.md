
### Remember
```
Do not update your existing Key Store if you just need to update information (API, SDK, Details).
The existing Key Store is needed when updating existing Application in Google Play.
```
### Generate Google Play Key Store
Check location of your SDK
```
$/usr/libexec/java_home
```
Go to the SDK folder
```
$cd /Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home
```
Run the Command below to Generate the Key Store
```
$sudo keytool -genkey -v -keystore my-upload-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
//You need to add the keystore password
```
Run the Command below to check the contents of my-upload-key.keystore
```
$keytool -list -v -keystore my-upload-key.keystore
//This will ask the keystore password
```
### Google Play Key Store in Gradle
```
To securely store the Key Store Settings you can place it inside the ~/.gralde/gradle.properties. Usually developers add it inside /android/gradle.properties this will be added in the git repository and anyone can see it.
```
```
Now in your gradle.properties add the configuration below.
```
```
MYAPP_UPLOAD_STORE_FILE=my-upload-key.keystore
MYAPP_UPLOAD_KEY_ALIAS=my-key-alias
MYAPP_UPLOAD_STORE_PASSWORD=<same-password-of-keystore>
MYAPP_UPLOAD_KEY_PASSWORD=<same-password-of-keystore>
```
```
Now the generated binary file my-upload-key.keystore file should be added inside the /android/app/my-upload-key.keystore.
```
### Add Signing Config
```
We will need the Config for the app to be Signed when we generate the AAB file (Android App Bundle). We can add the config below in /android/app/build.gradle.
```
```
android {
    ...
    defaultConfig {
        ...
        versionCode 1
        versionName "1.0.0"
    }
    signingConfigs {
        release {
            if (project.hasProperty('MYAPP_UPLOAD_STORE_FILE')) {
                storeFile file(MYAPP_UPLOAD_STORE_FILE)
                storePassword MYAPP_UPLOAD_STORE_PASSWORD
                keyAlias MYAPP_UPLOAD_KEY_ALIAS
                keyPassword MYAPP_UPLOAD_KEY_PASSWORD
            }
        }
    }
    buildTypes {
        release {
            ...
            signingConfig signingConfigs.release
        }
    }
}
...
```
```
You also need increment the versionCode if Google Play detected the AAB file is a new release while versionName is for display only.
```
### Remove the Existing Package to prevent Signature Incompibility
```
$adb uninstall "com.ivolumemanager"
```
### Generate the Release AAB file
```
$npx react-native build-android --mode=release

//This will generate the /bundle/release/ folder
```
```
This generate the AAB file can found in android/app/build/outputs/bundle/release/app-release.aab.
```
### Test the release build of App
```
You need to Uninstall the existing Application in your device to install the newer release version.
```
```
$npm run android -- --mode="release"
```
### Troubleshoot
Uploading .PEM for Resetting App Signing Key in App Integrity
```
$keytool -export -rfc -keystore my-app.keystore -alias my-app-alias -file upload_certificate.pem
```
