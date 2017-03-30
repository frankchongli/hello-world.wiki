sandbox
sandbox
------------
The [Mapbox Android SDK]({{site.url}}/android-sdk) is our vector maps library for Android. This guide will walk you through installing the Mapbox Android SDK with [Android Studio](http://developer.android.com/sdk/index.html), loading a map, placing a pin on it, and changing the map style.

**Heads up!** We're still actively developing the Mapbox Android SDK and will update this guide and add new ones as we improve its amazing features.

<h2 id='getting-started'>Getting started</h2>

Here's what you'll need to get started:

- [__An access token__]({{site.url}}/help/define-access-token). You can find your access tokens on your [account page]({{site.url}}/studio/account/tokens/).

- [__Android Studio__](http://developer.android.com/sdk/index.html). You can get this for free from Google.

- [__Google Play Developer Account__ (optional)](https://play.google.com/apps/publish/signup/). If you want to publish your app to Google Play, you'll need a Google Play developer account. Without one, you'll still be able to preview the app on an Android Virtual Device (AVD) or install the demo app from an SDK on a physical device.

<h2 id='android-studio'>Setting up Android Studio</h2>

Open Android Studio and go to File ‣ New ‣ New Project to create a new project (or select **Start a new Android Studio project**). Under **Configure your new project**:

- Name the project `My First Mapbox App`
- Set company domain to `mycompany.com`

![](https://www.mapbox.com/help/img/android/project-configure.png)

Under **Select the form factors your app will run on**, check "Phone and Tablet." For minimum SDK, `select API 15: Android 4.0.3 (IceCreamSandwich)`. This is the lowest API level currently supported by Mapbox Android SDK.

Click **Next** to advance to the activity selection screen. Select **Empty Activity** and click **Next**. Accept the default `Activity Name` and `Layout Name` and click **Finish**.

![](https://www.mapbox.com/help/img/android/activity-customize.png)

<h3 id="set-up-an-android-virtual-device">Set up an Android Virtual Device</h3>

Android Studio can help you set up virtual Android devices on your computer to help test your app while you develop. To set one up, click on the Android Virtual Device (AVD) Manager icon  <img src="https://www.mapbox.com/help/img/android/avd.png" class="inline" style="margin: 0" />, then click the **Create Virtual Device** button. From the **Phones** category, select **Nexus 5X** and click **Next**. Select the release you would like to test against (this guide was built using Marshmallow API level 23, x86, Android 6.0). Learn more about setting up an AVD from [Android Studio's documentation](http://developer.android.com/tools/help/avd-manager.html).

<h2 id='installing'>Installing Mapbox</h2>

We recommend installing with [Gradle](http://www.gradle.org/). This will automatically install the necessary dependencies and pull the SDK binaries from the Maven Central repository Mapbox Android SDK on Maven Central.

To install the current stable version, add this to your **Module Build File** `~/MyFirstMapboxApp/app/build.gradle`:

```groovy
repositories {
    mavenCentral()
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    testCompile 'junit:junit:4.12'
    compile 'com.android.support:appcompat-v7:24.1.1'
    // add the Mapbox SDK dependency below
    compile ('com.mapbox.mapboxsdk:mapbox-android-sdk:{{site.androidsdk}}@aar'){
        transitive=true
    }
}
```
<!--*-->

![](https://www.mapbox.com/help/img/android/build-gradle.png)

<h3 id='app-permissions'>App permissions</h3>

Add either a course or fine location permission in your project's `AndroidManifest.xml` file from `~/MyFirstMapboxApp/app/src/main/`:

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

If the app is targeting Android Marshmallow (API 23) or later it's [necessary to request permissions at runtime](https://developer.android.com/training/permissions/requesting.html).

<h3 id='access-tokens'>Access tokens</h3>

To use Mapbox services and APIs, such as maps, directions, and geocoding, you must have a Mapbox access token. Ask the Mapbox China team for an access token. Once you've got your token, open `strings.xml` file from `~/MyFirstMapboxApp/app/src/main/res/values`.

![](https://www.mapbox.com/help/img/android/strings.png)

Add a new string for your access token:

{% capture codeblock %}
```xml
<resources>
    <string name="app_name">My First Mapbox App</string>
    <string name="access_token"><your access token here></string>
</resources>
```
{% endcapture %}
<div class='js-replace-token'>
{{codeblock | markdownify}}
</div>

Now open the `MainActivity.java` file and get a Mapbox instance in your `onCreate` method:

```java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        Mapbox.getInstance(this, getString(R.string.access_token));

        setContentView(R.layout.activity_main);
        ...
```

<h3 id='mapView'>MapView</h3>

The `MapView` class is the key component of our library. It behaves like any other `View` and its behavior can be changed statically with an [XML layout](http://developer.android.com/guide/topics/ui/declaring-layout.html) file, or programmatically during runtime.

To add the `MapView` as a layout element, replace the code in the `activity_main.xml` file from `~/MyFirstMapboxApp/app/src/main/res/layout/` with the following:

```xml
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    xmlns:mapbox="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".MainActivity">

    <com.mapbox.mapboxsdk.maps.MapView
        android:id="@+id/mapview"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</RelativeLayout>
```

Later on, you can call the `MapView` class programmatically within an Activity:

```java
findViewById(R.id.mapview);
```

<h3 id="MapboxMap">MapboxMap</h3>

Once you have declared and assigned your `MapView`, you will need to call `MapView.getMapAsync` to create a `MapboxMap` object. The `MapboxMap` object allows you to change styles and interact with your map.

```java
mapView.getMapAsync(new OnMapReadyCallback() {
            @Override
            public void onMapReady(MapboxMap mapboxMap) {

                // Interact with the map using mapboxMap here

            }
        });
```

Now you're ready to start building with Mapbox!

<h2 id='adding-a-map'>Adding a map</h2>

Let's add a map of Chicago to our app. To start, open your `My First Mapbox App` in Android Studio and navigate to `~/app/src/main/java/com.mycompany.myfirstmapboxapp/MainActivity.java`.

![Screenshot](https://www.mapbox.com/help/img/android/workspace.png)

We're going to use the `mapView` class we set up earlier to add a Mapbox map to our app. The app needs to know *when* to add the map, so we'll do so when the activity is initialized with `onCreate`.

```java
private MapView mapView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        MapboxAccountManager.start(this, getString(R.string.access_token));
        setContentView(R.layout.activity_main);

        // Create a mapView
        mapView = (MapView) findViewById(R.id.mapview);
        mapView.onCreate(savedInstanceState);
    }
```
<!--*-->

Next, use your new `mapView` class to create a `MapboxMap` object. `MapboxMap` has lots of built-in methods that will allow you to change map styles or camera position, add markers, and more. Create your `MapboxMap` inside an `OnMapReadyCallback`:

```java
private MapView mapView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        MapboxAccountManager.start(this, getString(R.string.access_token));
        setContentView(R.layout.activity_main);

        // Create a mapView
        mapView = (MapView) findViewById(R.id.mapview);
        mapView.onCreate(savedInstanceState);
       
        // Add a MapboxMap
        mapView.getMapAsync(new OnMapReadyCallback() {
            @Override
            public void onMapReady(MapboxMap mapboxMap) {

                // Customize map with markers, polylines, etc.

            }
        });
    }
```

<h3 id="configure-map-view">Configure your mapView</h3>

You can configure many of your map's characteristics, including starting camera position, and style URL, in your activity's layout file. Add the following to your activity's layout file, inside your `com.mapbox.mapboxsdk.maps.MapView` tags:

```xml
<com.mapbox.mapboxsdk.maps.MapView
    mapbox:mapbox_cameraTargetLat="41.885"
    mapbox:mapbox_cameraTargetLng="-87.679"
    mapbox:mapbox_styleUrl="@string/mapbox_style_mapbox_streets"
    mapbox:mapbox_cameraTilt="20"
    mapbox:mapbox_cameraZoom="12"
    ...
/>
```

When you've finished entering the above code, you will probably see some red warning text from Android Studio. This is because we haven't yet imported some of the classes we're referencing in `MainActivity.java`. You can automatically import these classes by pressing Alt + Enter (option + return on Mac). Alternatively, manually add the following to the top of your `MainActivity.java` file:

```java
import android.app.Activity;
import android.os.Bundle;

import com.mapbox.mapboxsdk.maps.MapView;
import com.mapbox.mapboxsdk.maps.MapboxMap;
import com.mapbox.mapboxsdk.maps.OnMapReadyCallback;
import com.mapbox.mapboxsdk.MapboxAccountManager;
```

Next, we'll handle the other types of events that might affect our map app:

```java

@Override
public void onStart() {
    super.onStart();
    mapView.onStart();
}

@Override
public void onResume() {
    super.onResume();
    mapView.onResume();
}

@Override
public void onPause() {
    super.onPause();
    mapView.onPause();
}

@Override
protected void onStop() {
  super.onStop();
  mapView.onStop();
}

@Override
public void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    mapView.onSaveInstanceState(outState);
}

@Override
public void onLowMemory() {
    super.onLowMemory();
    mapView.onLowMemory();
}

@Override
protected void onDestroy() {
    super.onDestroy();
    mapView.onDestroy();
}
```

Click the **Run 'app'** button <img src="https://www.mapbox.com/help/img/android/run.png" class="inline" style="margin: 0" /> to build your app. Android Studio will take a few seconds to build and if it finishes without errors, you'll be able to test drive it in the AVD you set up earlier.

![](https://www.mapbox.com/help/img/android/initial-map.png)

<h2 id='map-style'>Changing the map style</h2>

The Mapbox Android SDK comes bundled with a handful of map styles, so let’s try changing it up a bit. You can find a list of the current bundled styles with the Mapbox SDK's Style constant. Let’s use the `LIGHT` style (the version of Mapbox Light that conforms to the {{site.styleVersion}} release of the [GL style specification](https://www.mapbox.com/mapbox-gl-style-spec/)).

To set your map's initial style to `LIGHT`, open your `activity_main.xml` layout file and set `mapbox:mapbox_styleUrl` to 
`@string/mapbox_style_light`:

```xml
<com.mapbox.mapboxsdk.maps.MapView
    mapbox:mapbox_styleUrl="@string/mapbox_style_light"
    ...
/>
```

You can also change your style programmatically using `MapboxMap`'s `setStyleURL` method. Inside `onCreate()`, change the line that sets `mapboxMap`'s style to:

```java
mapboxMap.setStyleUrl(Style.LIGHT);
```

![](https://www.mapbox.com/help/img/android/change_style.png)
<h2 id='next-steps'>Next steps</h2>

You just built a small Android app with Mapbox! You can now create an Android Studio project, install the Mapbox SDK, and change the map style. Pat yourself on the back!
--------------
sandbox
sandbox
