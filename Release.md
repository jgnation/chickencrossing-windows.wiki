iOS
===
https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/SubmittingYourApp/SubmittingYourApp.html

When submitting app, Apple asks if you are using "Advertising Identifier (IDFA)".  I checked the first and last (limit ad traffic) boxes:
http://stackoverflow.com/questions/23124663/does-this-app-use-the-advertising-identifier-idfa-admob-6-8-0

Updating iOS:
Increment build number
Select new build in iTunes Connect
Submit

Android iOS
===========
Build the .apk file through Eclipse/ADT.
Install the .apk onto the phone with "adb install <path to apk>".