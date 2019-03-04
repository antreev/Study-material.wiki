## Sign up for '_Android developer Console_' a developer account
Sign up for an account on the **Android Developer Console.** 

## Create a new application
On the Developer Console select the Publish an Android Application option.
Fill out the details: Title, Short Description, Full Description.

## Prepare multimedia
Screenshots: I used the android emulator to take screenshots of my app.
Hi-res icon: I used the launcher icon. It was an SVG file, so I converted it to PNG using GIMP.
Feature graphic: This is an image that shows up on the top of the app download page in Google Play on mobile phones.

## Prepare code for release

_APK : Android Package is the package file format used by the Android operating system for distribution and installation of mobile apps and middleware._

Set code version and version name

## Build a release-ready APK
Android requires that all APKs be digitally signed with a certificate before they are installed on a device or updated. If you use Android App Bundles, you need to sign only your app bundle before you upload it to the Play Console, and App signing by Google Play takes care of the rest. However, you can also manually sign your app for upload to Google Play and other app stores.

The release-ready APK is different from the debug APK in that it is signed with certificate that is owned by the developer. This is done to ensure that updates to the app come from a verified source, i.e. a developer with access to the private key.

I recommend you follow the instructions here to create a signed APK.

Here are some important take-away points:

* Android Studio -> Build -> Generate Signed APK
* A Java Keystore (JKS) is a repository of public-private key pairs.
* You must sign all APKs with the same key pair.
* Losing a key-pair consequences that you will not be able to push updates to your app.

## Upload APK
Go back to the Developer Console and click on Manage Releases. Then create a Production Release and upload your signed APK.

_Android has its own virtual machine called **DVM(Dalvik Virtual Machine)**,which is used for executing the android application_

## Android Architecture
### Four main Layers of Android architecture are 
1. Applications
2. Application Framework
3. Libraries and Android Runtime
4. Linux Kernel