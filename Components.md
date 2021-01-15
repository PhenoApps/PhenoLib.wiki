
Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Android Library Builder and the Android Library.  Go to [Using](Using) to see how to use the Android Library from another Android project.

### Scaffolding
Android Library Builder is a minimal Android Phone and Tablet app.  It is the scaffolding used to build and test an [Android library](https://developer.android.com/studio/projects/android-library.html) called Android Library.  The app also contains the library itself.  The library builder part consists of classes in three packages.  Two classes, [`MainActivity`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/androidlibrarybuilder/MainActivity.java) and [`WebViewActivity`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/androidlibrarybuilder/WebViewActivity.java), are inside the first package, `org.wheatgenetics.androidlibrarybuilder`, inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.  The other packages, `org.wheatgenetics.usb` and `org.wheatgenetics.androidlibrarybuilder.mstrdtl`, are also inside `app`.

### 1.  Overview and Utility Classes
Android Library is the Android library.  It provides eight features: utility classes, [`PermissionDir`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/androidlibrary/PermissionDir.java) and [`RequestDir`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/androidlibrary/RequestDir.java), [`ChangeLogAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/changelog/ChangeLogAlertDialog.java), [`BarcodeScanner`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/zxing/BarcodeScanner.java), a [`SharedPreferences`](https://developer.android.com/reference/android/content/SharedPreferences.html) wrapper, [`AboutAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/AboutAlertDialog.java), `Scale`, and master-detail items.  Utility classes and `Dir`s are inside the package `org.wheatgenetics.androidlibrary`, `ChangeLogAlertDialog` is inside the package `org.wheatgenetics.changelog`, and `BarcodeScanner` is inside the package `org.wheatgenetics.zxing`.  The `SharedPreferences` wrapper is inside the `org.wheatgenetics.sharedpreferences` package.  `AboutAlertDialog` is in `org.wheatgenetics.about` and `Scale` is in `org.wheatgenetics.usb`.  Master-detail items are in `org.wheatgenetics.androidlibrary.mstrdtl`.  All classes are inside the module named `androidlibrary`.

Four of the utility classes are `AlertDialog` base classes.  A [class diagram](AlertDialog.png) shows some of their members and how they are related to each other.

Four of the utility classes are `EditorActionListener` classes.  A [class diagram](EditorActionListener.png) shows some of their members and how they are related to each other.

### 2.  `PermissionDir` and `RequestDir`

##### 2.a) `PermissionDir`
`org.wheatgenetics.androidlibrary.PermissionDir` is an indirect subclass of `org.wheatgenetics.javalib.Dir`.  `org.wheatgenetics.javalib.Dir` is a superclass of `org.wheatgenetics.androidlibrary.PermissionDir`.  The superclass has a `permissionGranted()` method whose purpose is to find out if permission to write to external public storage has been granted.  Since determining if this permission has been granted or not granted can only be accomplished at the Android (not the Java) layer the superclass&rsquo;s method always returns false without actually checking.  The subclass&rsquo;s method does check and returns true if permission has been granted and false if permission has not been granted.

The subclass also overrides `createIfMissing()`.  Inside the body of the overridden method `super.createIfMissing()` is called so that the new method does the same thing as the old method: create the `PermissionDir` if it isn&rsquo;t already created.  Afterwards, the new method calls `org.wheatgenetics.androidlibrary.Utils.makeFileDiscoverable()` on `blankHiddenFile` so that the `PermissionDir` will be discoverable.

##### 2.b) `RequestDir`
`RequestDir` is an indirect subclass of `org.wheatgenetics.javalib.Dir`.  The superclass has a `requestPermission()` method whose purpose is to request from the user permission to write to external public storage.  Since requesting this permission can only be accomplished at the Android (not the Java) layer the superclass&rsquo;s method always returns false to indicate that permission was not requested.  The subclass&rsquo;s method does request permission and returns true to indicate that it did so.

When each `RequestDir` instance is created it is initialized with an `activity` and a `requestCode`.  Inside `requestPermission()` this `activity` and `requestCode` are passed when `androidx.core.app.ActivityCompat.requestPermissions()` is called.  If `activity` overrides `onRequestPermissionsResult(int, String[], int[])` it can receive back this `requestCode`.  This would be useful if `activity` creates multiple `RequestDir`s with different `requestCode`s.  `activity` could then request permission from multiple places knowing that after permission has been granted requesting it again has no effect.  `activity` is therefore freed from having to remember if it has already requested permission and can then always request permission whether it needs it or not.

### 3.  `ChangeLogAlertDialog`
`ChangeLogAlertDialog` uses [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java).  This means Android Library Builder must use Java Library.  To see how, visit [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) in its Wiki.

### 4.  `BarcodeScanner`
`BarcodeScanner` is a thin wrapper around the impressive [Zebra Crossing project](https://github.com/zxing/zxing).

The `androidlibrary` module also has a `com.google.zxing.integration.android` package.  The name of this second package was specifically chosen to obviate the need to edit source files copied from the Zebra Crossing project: [`IntentIntegrator.java`](https://github.com/zxing/zxing/blob/master/android-integration/src/main/java/com/google/zxing/integration/android/IntentIntegrator.java) and [`IntentResult.java`](https://github.com/zxing/zxing/blob/master/android-integration/src/main/java/com/google/zxing/integration/android/IntentResult.java).  These classes are copied into the package as is and not edited at all.

Because `BarcodeScanner` serves as a wrapper, it and its package are all that need to be `import`ed by users of the library.  `com.google.zxing.integration.android` need not be surfaced to users of the library, nor do the classes inside of it need to be.  `org.wheatgenetics.androidlibrarybuilder` and `MainActivity` need not be surfaced nor can they be (they are not in the library -- only in the app).

`IntentIntegrator.java` and `IntentResult.java` themselves are wrappers around the [Barcode Scanner](https://play.google.com/store/apps/details?id=com.google.zxing.client.android) app.  They use the [Intent](https://developer.android.com/reference/android/content/Intent.html) mechanism to communicate with the app.  If the app is not installed the user will be prompted to install it.

Because Android Library contains everything in [ZXing Library](https://github.com/PhenoLibs/ZXingLibraryBuilder) using Android Library means there is no need to use ZXing Library.  You may want to not use Android Library and instead use ZXing Library if you just want `BarcodeScanner` without the other things that Android Library provides.

Android Library consists of not only the three classes described above but also two resources that can be used in your user interface.  They are the options menu named `camera_options_menu` and the options menu item named `cameraOptionsMenuItem`.  Both of them can be accessed by using the `org.wheatgenetics.androidlibrary.R` class.  This is what `MainActivity` does.

### 5.  `SharedPreferences` Wrapper
The `SharedPreferences` wrapper is actually two wrappers: [`BaseSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/BaseSharedPreferences.java) and [`UpdateVersionSharedPreferences`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/sharedpreferences/UpdateVersionSharedPreferences.java).  (You should use one or the other but not both.)  Although `BaseSharedPreferences` is abstract it has no abstract methods that *must* be overridden&mdash;it is abstract simply because by itself it does nothing useful.  `UpdateVersionSharedPreferences` descends from `BaseSharedPreferences` and adds the `updateVersion` `int` shared preference.

### 6.  `AboutAlertDialog`
[`AboutAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/AboutAlertDialog.java) <span style="white-space:nowrap">a) displays</span> messages and provides access to <span style="white-space:nowrap">b) `ChangeLogAlertDialog`</span> and <span style="white-space:nowrap">c) `OtherAppsAlertDialog`.</span>

##### 6.a) Display Messages
If you populate the constructor&rsquo;s `msgs[]` parameter your messages will be displayed by `AboutAlertDialog`.  Caveat: Only the first three messages will be displayed.  Also, `AboutAlertDialog` will not break if `msgs == null` or `msgs.length == 0`.  In those cases `AboutAlertDialog` will be shown but without messages.

##### 6.b) Provide Access to `ChangeLogAlertDialog`
The constructor&rsquo;s `versionName` parameter forms part of the text of the link that, when tapped, shows a `ChangeLogAlertDialog`.  Before you get too impressed with `AboutAlertDialog` let me confess that you are the one who actually shows the `ChangeLogAlertDialog` via the constructor&rsquo;s `versionOnClickListener`.  The reason for this apparent laziness is given below.

##### 6.c) Provide Access to `OtherAppsAlertDialog`
`AboutAlertDialog` has a link that, when tapped, shows an `OtherAppsAlertDialog`.  `AboutAlertDialog` passes the value you pass in its constructor&rsquo;s `suppressIndex` parameter to `OtherAppsAlertDialog`.

[`OtherAppsAlertDialog`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/about/OtherAppsAlertDialog.java) displays [phenoApps](http://wheatgenetics.org/apps).  When `AboutAlertDialog` instantiates `OtherAppsAlertDialog` `AboutAlertDialog` tells `OtherAppsAlertDialog` what app it is in so that it can suppress it (prevent it from being displayed), hence the name: show the *other* apps.  It is possible, however, to display all the apps by using the `NONE` `Index`.

`OtherAppsAlertDialog` can be used directly: it is not necessary to use `AboutAlertDialog` in order to display other phenoApps.  If you want to use `OtherAppsAlertDialog` directly, you may find the [dependency diagram](AboutAlertDialog.png) useful.

##### 6.d) Apparent Laziness
`AboutAlertDialog` works hard to provide access to `OtherAppsAlertDialog` but does very little work to provide access to `ChangeLogAlertDialog`.  This was done because the code that Android Library is written for already has code that displays `ChangeLogAlertDialog` but has *no* code that displays `OtherAppsAlertDialog`.  Rather than duplicating the existing code `AboutAlertDialog` wants you to share that code with it.

### 7.  `Scale`
[`Scale`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/usb/Scale.java) works with [ELANE USB Plus 5kg](http://www.elane.net/index.php?go=usb_plus5kg&category=usb_scales) and [ELANE USB PS2000 5kg](http://www.elane.net/index.php?go=usb_ps2000_5kg&category=usb_scales) scales.  Use `formattedRead()` to read data and have it in a formatted form (weight in grams).

[`ScaleReader`](https://github.com/PhenoLibs/AndroidLibraryBuilder/blob/master/androidlibrary/src/main/java/org/wheatgenetics/usb/ScaleReader.java) works in the background to continuously read the scale.  To make it start reading call `execute()`.  To make it stop reading call `cancel()`.

Although the [class diagram](Scale.png) is helpful for further development it is not necessary for just using the code.

`Scale` and `ScaleReader` are two ways to work with a scale.  You should use one or the other but not both.

The Scale code uses [`Utils`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Utils.java).  This means Android Library Builder must use Java Library.  To see how, visit [Using](https://github.com/PhenoLibs/JavaLibraryBuilder/wiki/Using) in its Wiki.

The app that imports Android Library and wants to work with a scale must make two resource changes: `device_filter.xml` and `AndroidManifest.xml`.

First, `device_filter.xml`: If the `xml/` directory doesn&rsquo;t already exist inside `app/src/main/res/` then you must create it.  Then, create `device_filter.xml` inside of the directory with the following contents:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <usb-device vendor-id="31612" />
</resources>
```

(`31612` is ELANE&rsquo;s vendor id.)

Second, `AndroidManifest.xml`: Add the following elements to `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    <uses-feature android:name="android.hardware.usb.host" android:required="false" />
    .
    .
    .
    <application . . .>
        <activity android:name=".MainActivity">
            <intent-filter>
                <action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED" />
            </intent-filter>

            <meta-data
                android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"
                android:resource="@xml/device_filter" />
            .
            .
            .
        </activity>
    </application>
</manifest>
```

### 8.  Master-Detail Items
[Master-detail items](https://github.com/PhenoLibs/AndroidLibraryBuilder/wiki/MasterDetail) work in conjunction with the [Java Library](https://github.com/PhenoLibs/JavaLibraryBuilder).



# ItemFragment
### Description
A fragment representing item content.  This fragment is contained in either a `ListActivity` in two-pane mode or in an `ItemActivity` in one-pane mode.
### `mstrdtl_item_fragment.xml`
-  Contains `masterDetailItemContentTextView`, `upItemButton`, `changeItemButton`, `deleteItemButton`, and `downItemButton`.
### `ItemFragment.java`
-  Depends on `mstrdtl_item_fragment.xml`.
-  Depends on `Item`.  Displays `Item` content.  May move or delete `Item` or change `Item` content.
-  Expects position to be passed as argument.  Uses position to `get()` `Item`.



# ItemActivity
### Description
An activity representing item content.  This activity is only used in one-pane mode.  In two-pane mode item content is presented side-by-side with a list of items in a `ListActivity`.
### `mstrdtl_item_activity.xml`
-  Contains `CollapsingToolbarLayout`.

### `ItemActivity`
-  Depends on `mstrdtl_item_activity.xml`.
-  Depends on `ItemFragment`.  Creates `ItemFragment`.
-  Expects position to be passed as argument.  Passes position as argument to `ItemFragment`.
-  Is abstract.  Subclasses must implement `items()` and `listActivityClass()`.



# mstrdtl_list_item.xml
-  `LinearLayout` that contains `masterDetailListItemPositionTextView` and `masterDetailListItemTitleTextView`.
-  This layout is inflated/created by the `Adapter` and then passed to the `ViewHolder` constructor as the `itemView` parameter.
-  It *is* the `itemView`.



# ViewHolder
-  Holds `itemView`.  `itemView` is created by the `Adapter`.  The `Adapter` holds the `itemView` only long enough to pass it to the `ViewHolder` constructor as the `itemView` parameter.  Once `itemView` is passed the `Adapter` throws away all knowledge of the `itemView`: the `Adapter` does not hold the `itemView`.
-  `ViewHolder` depends on `mstrdtl_list_item.xml`.  `ViewHolder` finds `masterDetailListItemPositionTextView` and `masterDetailListItemTitleTextView`.
-  `ViewHolder` uses `org.wheatgenetics.javalib.mstrdtl.Item`.  `bind()` uses `item` parameter to set `positionTextView` text and `titleTextView` text.
-  `bind()` binds `onClickListener` parameter to `itemView`.  `bind()` holds `itemView` which holds `onClickListener`.  `onClickListener` is created by the `Adapter`.  The `Adapter` holds the `onClickListener` only long enough to pass it to `bind()` as the `onClickListener` parameter.  Once `onClickListener` is passed the `Adapter` throws away all knowledge of the `onClickListener`: the `Adapter` does not hold the `onClickListener`.



# Adapter
-  Depends on `mstrdtl_list_item.xml`.  Depends on `ViewHolder`.  Inflates/creates `mstrdtl_list_item.xml` and then passes it to the `ViewHolder` constructor.  Does not hold `mstrdtl_listItem.xml`.
-  Creates `ViewHolder`.
-  Uses `org.wheatgenetics.javalib.mstrdtl.Items`.  Holds `items`.  Gets `item` from `items` so it can be passed to `ViewHolder.bind()` so `ViewHolder.bind()` can set `TextView` texts.
-  Creates `onClickListener` and then binds it to `ViewHolder`.  Does not hold `onClickListener`.
-  Is abstract.  Subclasses must implement `makeOnClickListener()`.



# TwoPaneAdapter
-  Subclass of Adapter.
-  Depends on `Item`, `Items`, and `ItemFragment`.



# OnePaneAdapter:
-  Abstract subclass of `Adapter`.
-  Depends on `Item`, `Items`, and `ItemFragment`.



# mstrdtl_list_container.xml
-  Depends on `mstrdtl_list_item.xml`.



# ListActivity
### Description
An activity representing a list of items.  This activity has different presentations for one-pane and two-pane mode.  In one-pane mode, the activity presents a list of items which, when tapped, opens an `ItemActivity` that presents item content.  In two-pane mode, the activity presents the list of items and item content side-by-side using two vertical panes.
### `mstrdtl_list_activity.xml`
-  Depends on `mstrdtl_list_container.xml`.
### `ListActivity.java`
-  Depends on `mstrdtl_list_activity.xml`, `Items`, `Adapter`, `TwoPaneAdapter`, `ItemFragment`, `OnePaneAdapter` and `Item`.
-  Is abstract.  Subclasses must implement `items()` and `makeOnePaneAdapter()`.




Keep reading this page for an overview.  Jump to [Developing](Developing) to find out what you must do to further develop Java Library Builder and the Java Library.  Go to [Using](Using) to see how to use the Java Library from another Android project.

### Scaffolding
Java Library Builder is a minimal Android Phone and Tablet app.  It is the scaffolding used to build and test a [Java Library](https://developer.android.com/studio/projects/android-library.html) called Java Library.  The app also contains the library itself.  The builder part consists of two classes, [`MainActivity`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/javalibrarybuilder/MainActivity.java) and [`WebViewActivity`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/app/src/main/java/org/wheatgenetics/javalibrarybuilder/WebViewActivity.java), inside the package `org.wheatgenetics.javalibrarybuilder` inside the [module](https://developer.android.com/studio/projects/index.html#ApplicationModules) named `app`.

### 1.  Overview and Utility Classes
Java Library is the Java Library.  It consists of utility classes ([`Utils`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Utils.java), [`Dir`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/Dir.java), and [`CsvWriter`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/javalib/CsvWriter.java)), [`ChangeLog`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/org/wheatgenetics/changelog/ChangeLog.java), [comma-separated value](https://en.wikipedia.org/wiki/Comma-separated_values) classes ([`CsvReader`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/com/csvreader/CsvReader.java) and [`CsvWriter`](https://github.com/PhenoLibs/JavaLibraryBuilder/blob/master/javalib/src/main/java/com/csvreader/CsvWriter.java)), master-detail items, and a BrAPI client SDK.   `Utils`, `Dir`, and `CsvWriter` are inside the package `org.wheatgenetics.javalib`, `ChangeLog` is inside the package `org.wheatgenetics.changelog`, `CsvReader` and `CsvWriter` are inside the package `com.csvreader`, master-detail items are inside the package `org.wheatgenetics.javalib.mstrdtl`, and the BrAPI client SDK is inside the packages `io.swagger.client` and `org.wheatgenetics.brapi1_3`.  All classes are inside the module named `javalib`.

`CsvReader` and `CsvWriter` are from the [Java CSV Library](https://sourceforge.net/projects/javacsv/).  Documentation is available for [download](https://sourceforge.net/projects/javacsv/files/) or [online](http://javacsv.sourceforge.net).

### 2.  Master-Detail Items
Master-detail items are described by the two interfaces `Item` and `Items`.  They work in conjunction with the [Android Library](https://github.com/PhenoLibs/AndroidLibraryBuilder).

<img src="mstrdtl.png" alt="Master-Detail Interfaces" />

### 3.  `Dir`
The Java Library Builder app tests the Java Library utility class `Dir`.  It does so by creating three instances and calling `list()` on each one.  Why three instances and not one?  Because each instance receives a different `path` parameter in its constructor.  The `path` parameters differ from each other in that they each represent a distinct storage option.

`path`                                                |storage option
------------------------------------------------------|------------------------
`android.content.Context.getFiles()`                  |internal storage
`android.content.Context.getExternalFilesDir()`       |external private storage
`android.os.Environment.getExternalStorageDirectory()`|external public storage

In order for the third (external public storage) instance&rsquo;s `list()` to work the following element had to be added to the Java Library Builder app&rsquo;s `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    .
    .
    .
    <application . . .>
        <activity . . .>
            .
            .
            .
        </activity>
    </application>
</manifest>
```

If `compileSdkVersion` is 22 or lower adding the element to `AndroidManifest.xml` is sufficient for getting the third instance to work.  If `compileSdkVersion` is 23 or higher adding the element is necessary not but not sufficient: the app also must get permission from the user.  This is done in the [Android Library](https://github.com/PhenoLibs/AndroidLibraryBuilder) which subclasses `PermissionDir`.

### 4.  `get()`
In order for `Utils.get()` and `Utils.threadedGet()` to work the following element had to be added to the Java Library Builder app&rsquo;s `app/src/main/AndroidManifest.xml`:

```xml
<manifest . . .>
    <uses-permission android:name="android.permission.INTERNET" />
    .
    .
    .
    <application . . .>
        <activity . . .>
            .
            .
            .
        </activity>
    </application>
</manifest>
```
If you want to use one of these methods and your manifest lacks the permission then you should add it.

### 5.  BrAPI Client SDK
The BrAPI client SDK is three things.  First, it is the code a) generated by using the SwaggerHub website and b) written by Selby.  This code, a) and b), can be found in `io.swagger.client`.

Second, it is the code I (Pete Rosario) wrote to help me use the code in `io.swagger.client`.  (My code consists of, a lot of the time, subclasses of generated classes.)  My code can be found in `org.wheatgenetics.brapi1_3`.  

Third, the BrAPI client SDK is the JUnit tests I wrote.



