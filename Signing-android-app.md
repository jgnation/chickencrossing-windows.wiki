From here: http://developer.android.com/tools/publishing/app-signing.html

Signing Your App Manually
=========================

You do not need Android Studio to sign your app. You can sign your app from the command line using standard tools from the Android SDK and the JDK. To sign an app in release mode from the command line:

    Generate a private key using keytool. For example:

    $ keytool -genkey -v -keystore my-release-key.keystore
    -alias alias_name -keyalg RSA -keysize 2048 -validity 10000

    This example prompts you for passwords for the keystore and key, and to provide the Distinguished Name fields for your key. It then generates the keystore as a file called my-release-key.keystore. The keystore contains a single key, valid for 10000 days. The alias is a name that you will use later when signing your app.

    Compile your app in release mode to obtain an unsigned APK.

    Sign your app with your private key using jarsigner:

    $ jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA1
    -keystore my-release-key.keystore my_application.apk alias_name

    This example prompts you for passwords for the keystore and key. It then modifies the APK in-place to sign it. Note that you can sign an APK multiple times with different keys.

    Verify that your APK is signed. For example:

    $ jarsigner -verify -verbose -certs my_application.apk

    Align the final APK package using zipalign.

    $ zipalign -v 4 your_project_name-unaligned.apk your_project_name.apk

    zipalign ensures that all uncompressed data starts with a particular byte alignment relative to the start of the file, which reduces the amount of RAM consumed by an app.

**NOTE:** An apk build from eclipse is already signed _in debug mode_.  An apk signed in debug mode cannot be uploaded to the Google Play Developer Console. To create a _release_ version of the apk, right click the project in eclipse and go to **Export > Android > Export Android Application** and follow the directions.

**NOTE:** Oddly, when exporting an android app from eclipse, I received the following error:
```Conversion to Dalvik format failed with error 1```.  I fixed this by turn off the _Build Automatically_ feature under the eclipse menu **Project > Build Automatically**.  Don't forget to turn it back on after exporting!
http://stackoverflow.com/questions/2680827/conversion-to-dalvik-format-failed-with-error-1-on-external-jar
