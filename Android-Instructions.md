### Repository

This library is available from Maven github repository.

* Maven github repository

```groovy
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/persado/eapi-mobile-sdk")
    }
}
```

### Dependency

Package name is `com.persado.enterprise.apiclient`
latest_version ca be identified as the latest release. This example is using version 0.1

Add the dependency to your dependencies
* groovy

```groovy
    dependencies {
        // ...
        implementation "com.persado.enterprise.apiclient:mobilesdk-android:${latest_version}"
    }
```

* kts

```kotlin
    dependencies {
        implementation("com.persado.enterprise.apiclient:mobilesdk-android:${latest_version}")
    }
```

### Permissions

Add permissions to AndroidManifest.xml
```xml
<manifest>
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.INTERNET" />
</manifest>
```

### Initialize

You must initialize the PSDClient in your applicaton.
PSDClient needs an application identifier ("app-id") which will be given to users by [Persado](https://www.persado.com/) 
PSDClient can be initialized in two ways synchronous and asynchronous.
Synchronous might delay initialization of the app. It waits until the content is loaded. 
Asynchronous happens in the background without delaying other processing. You can access the content as long as it is ready. 

```kotlin
   /* Optional values in PSDClient builder are:
     1. env : enum Environment (LOCAL, QA, QAAWS, STG, PROD) default value PROD.
        sets the PersadoAPI environment
     2. qaMode : Boolean default value false -> fetch LIVE and EXPIRED campaigns
        ability to get campaigns that are in DRAFT, PENDING and SCHEDULED state
     synchronous
    */
    PSDClient.Builder("app-id").build().initialize()
    //asynchronous
    PSDClient.Builder("app-id").build().initialize{/* callback method here*/ }
```
### How to use
#### Serving
This is a simple example that just gets the text content served from PersadoAPI regardless and sets it as a value to a text view. In different content types the usage of the returned content might differ.
During initialization all campaigns that are bundled to the given app-id are stored in the application storage. You can access the storage as you can see in the example below in order to get campaign_identifier. 

```kotlin
    val campaignIdentifiers = PSDContent().getPSDResponse()?.variantResponseMap?.keys
```
From set campaignIdentifiers (this value could be null) you can select an identifier and find the touchpoints available for this.

```kotlin
   val touchpoints = PSDContent().getCampaignContent("campaign_identifier")?.touchpoints
``` 

Set content to text view example:

```kotlin
   fun setPersadoContent(){
       setContentView(R.layout.activity_main)
       val tv: TextView = findViewById(R.id.text_view)
       val tp: TouchpointVariantResponse? =
           PSDContent().getTouchpointContent("campaign_identifier", "touchpoint_name")
       if (tp != null) {
           tv.text = tp.content
       }
   }

//synchronous call the method after initialize method 
    PSDClient.Builder("your app-id").build().initialize()
    setPersadoContent()

//asynchronous call the method as a callback in initialization
    PSDClient.Builder("your app-id").build().initialize{setPersadoContent()}

```
#### Tracking

```kotlin
   /* Optional value in PSDTrack :
      * env : enum Environment (LOCAL, QA, QAAWS, STG, PROD) default value PROD.
        sets the PersadoAPI environment
     Parameters
     trackAction: enum TrackAction CLICK, CONVERT, VIEW)
     campaign_identifier: String 
    */
   fun trackPersado(){
      PSDTrack()
        .track(TrackAction.CLICK,"campaign_identifier")
   }
//synchronous call the method after initialize method 
    PSDClient.Builder("your app-id").build().initialize()
    trackPersado()

//asynchronous call the method as a callback in initialization
    PSDClient.Builder("your app-id").build().initialize{trackPersado()}

```

