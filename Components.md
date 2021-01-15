ItemFragment
Description

A fragment representing item content. This fragment is contained in either a ListActivity in two-pane mode or in an ItemActivity in one-pane mode.
mstrdtl_item_fragment.xml

    Contains masterDetailItemContentTextView, upItemButton, changeItemButton, deleteItemButton, and downItemButton.

ItemFragment.java

    Depends on mstrdtl_item_fragment.xml.
    Depends on Item. Displays Item content. May move or delete Item or change Item content.
    Expects position to be passed as argument. Uses position to get() Item.

ItemActivity
Description

An activity representing item content. This activity is only used in one-pane mode. In two-pane mode item content is presented side-by-side with a list of items in a ListActivity.
mstrdtl_item_activity.xml

    Contains CollapsingToolbarLayout.

ItemActivity

    Depends on mstrdtl_item_activity.xml.
    Depends on ItemFragment. Creates ItemFragment.
    Expects position to be passed as argument. Passes position as argument to ItemFragment.
    Is abstract. Subclasses must implement items() and listActivityClass().

mstrdtl_list_item.xml

    LinearLayout that contains masterDetailListItemPositionTextView and masterDetailListItemTitleTextView.
    This layout is inflated/created by the Adapter and then passed to the ViewHolder constructor as the itemView parameter.
    It is the itemView.

ViewHolder

    Holds itemView. itemView is created by the Adapter. The Adapter holds the itemView only long enough to pass it to the ViewHolder constructor as the itemView parameter. Once itemView is passed the Adapter throws away all knowledge of the itemView: the Adapter does not hold the itemView.
    ViewHolder depends on mstrdtl_list_item.xml. ViewHolder finds masterDetailListItemPositionTextView and masterDetailListItemTitleTextView.
    ViewHolder uses org.wheatgenetics.javalib.mstrdtl.Item. bind() uses item parameter to set positionTextView text and titleTextView text.
    bind() binds onClickListener parameter to itemView. bind() holds itemView which holds onClickListener. onClickListener is created by the Adapter. The Adapter holds the onClickListener only long enough to pass it to bind() as the onClickListener parameter. Once onClickListener is passed the Adapter throws away all knowledge of the onClickListener: the Adapter does not hold the onClickListener.

Adapter

    Depends on mstrdtl_list_item.xml. Depends on ViewHolder. Inflates/creates mstrdtl_list_item.xml and then passes it to the ViewHolder constructor. Does not hold mstrdtl_listItem.xml.
    Creates ViewHolder.
    Uses org.wheatgenetics.javalib.mstrdtl.Items. Holds items. Gets item from items so it can be passed to ViewHolder.bind() so ViewHolder.bind() can set TextView texts.
    Creates onClickListener and then binds it to ViewHolder. Does not hold onClickListener.
    Is abstract. Subclasses must implement makeOnClickListener().

TwoPaneAdapter

    Subclass of Adapter.
    Depends on Item, Items, and ItemFragment.

OnePaneAdapter:

    Abstract subclass of Adapter.
    Depends on Item, Items, and ItemFragment.

mstrdtl_list_container.xml

    Depends on mstrdtl_list_item.xml.

ListActivity
Description

An activity representing a list of items. This activity has different presentations for one-pane and two-pane mode. In one-pane mode, the activity presents a list of items which, when tapped, opens an ItemActivity that presents item content. In two-pane mode, the activity presents the list of items and item content side-by-side using two vertical panes.
mstrdtl_list_activity.xml

    Depends on mstrdtl_list_container.xml.

ListActivity.java

    Depends on mstrdtl_list_activity.xml, Items, Adapter, TwoPaneAdapter, ItemFragment, OnePaneAdapter and Item.
    Is abstract. Subclasses must implement items() and makeOnePaneAdapter().


Keep reading this page for an overview. Jump to Developing to find out what you must do to further develop Java Library User. Go to Using to see how to use the Java Library.
Scaffolding

Java Library User is a minimal Android Phone and Tablet app. It is the scaffolding used to test a Java Library called Java Library. It consists of two classes, MainActivity and WebViewActivity, inside the package org.wheatgenetics.javalibraryuser inside the module named app.
1. Overview and Utility Classes

Java Library is the Java Library. It consists of utility classes (Utils, Dir, and CsvWriter), ChangeLog, comma-separated value classes (CsvReader and CsvWriter), master-detail items, and a BrAPI client SDK. Utils, Dir, and CsvWriter are inside the package org.wheatgenetics.javalib, ChangeLog is inside the package org.wheatgenetics.changelog, CsvReader and CsvWriter are inside the package com.csvreader, master-detail items are inside the package org.wheatgenetics.javalib.mstrdtl, and the BrAPI client SDK is inside the packages io.swagger.client and org.wheatgenetics.brapi1_3.

CsvReader and CsvWriter are from the Java CSV Library. Documentation is available for download or online.
2. Master-Detail Items

Master-detail items are described by the two interfaces Item and Items. They work in conjunction with the Android Library.
Master-Detail Interfaces
3. Dir

The Java Library User app tests the Java Library utility class Dir. It does so by creating three instances and calling list() on each one. Why three instances and not one? Because each instance receives a different path parameter in its constructor. The path parameters differ from each other in that they each represent a distinct storage option.
path 	storage option
android.content.Context.getFiles() 	internal storage
android.content.Context.getExternalFilesDir() 	external private storage
android.os.Environment.getExternalStorageDirectory() 	external public storage

In order for the third (external public storage) instance’s list() to work the following element had to be added to the Java Library User app’s app/src/main/AndroidManifest.xml:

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

If compileSdkVersion is 22 or lower adding the element to AndroidManifest.xml is sufficient for getting the third instance to work. If compileSdkVersion is 23 or higher adding the element is necessary not but not sufficient: the app also must get permission from the user. This is done in the Android Library which subclasses PermissionDir.
4. get()

In order for Utils.get() and Utils.threadedGet() to work the following element had to be added to the Java Library User app’s app/src/main/AndroidManifest.xml:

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

If you want to use one of these methods and your manifest lacks the permission then you should add it.
5. BrAPI Client SDK

The BrAPI client SDK is three things. First, it is the code a) generated by using the SwaggerHub website and b) written by Selby. This code, a) and b), can be found in io.swagger.client.

Second, it is the code I (Pete Rosario) wrote to help me use the code in io.swagger.client. (My code consists of, a lot of the time, subclasses of generated classes.) My code can be found in org.wheatgenetics.brapi1_3.

Third, the BrAPI client SDK is the JUnit tests I wrote.