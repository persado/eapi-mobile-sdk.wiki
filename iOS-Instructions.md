### Cocoapods
Prerequisites:
* Xcode
* [Cocoapods Manager](https://cocoapods.org/)

In your pod file add the following
```java
target 'your_application' do
 use_frameworks!
 platform :ios, '15.2'
 pod 'mobilesdk', :git => 'https://github.com/persado/eapi-mobile-sdk.git', :tag => 'latest_mobilesdk_version'
end
```
Through terminal go to your_application base path and install the cocoapods with the following command:
```shell
pod install
```
Or update them if already installed :
```shell
pod update
```

Inside your application add :
```java
import mobilesdk
```
Note: In podDebug, podSimulator branches there are pod frameworks builded for debug or simulator usage you
***
 can access them with the following changes
```java
target 'your_application' do
 use_frameworks!
 platform :ios, '15.2'
 pod 'mobilesdk', :git => 'https://github.com/persado/eapi-mobile-sdk.git', :branch => 'podSimulator'
end
```

### Manual Framework installation

Prerequisites :Xcode
* Download the valid framework for your case (debug, release or debug-simulator) from [here](https://github.com/persado/eapi-mobile-sdk/tree/main/frameworks)
* Frameworks are build for iOS devices with version 15.2
* Go to your app "Build Phases" tab and add the framework in "Link Binary with Libraries" section
  ![](https://github.com/persado/eapi-mobile-sdk/blob/main/images/Screenshot%202022-01-18%20at%202.24.30%20PM.png)
* Open "Build Settings" and in the "Framework search Paths" add the path where the downloaded framework is located ![](https://github.com/persado/eapi-mobile-sdk/blob/main/images/Screenshot%202022-01-18%20at%202.25.30%20PM.png)
* Open "General" tab in the "Frameworks, Libraries, and Embedded Content select Embed & Sign"
* Import the framework in your class
  ```kotlin
   import mobilesdk
  ```

### Initialize

You must initialize the PSDClient in your applicaton.
PSDClient needs an application identifier ("app-id") which will be given to users by [Persado](https://www.persado.com/) 
PSDClient can be initialized in two ways synchronous and asynchronous.
Synchronous might delay initialization of the app. It waits until the content is loaded. 
Asynchronous happens in the background without delaying other processing. You can access the content as long as it is ready. 

```objective-c
   /* Optional values in PSDClient builder are:
     1. env : enum Environment (LOCAL, DEV, QA, QAAWS, STG, PROD) default value PROD.
        sets the PersadoAPI environment
     2. qaMode : Boolean default value false -> fetch LIVE and EXPIRED campaigns
        ability to get campaigns that are in DRAFT, PENDING and SCHEDULED state
     synchronous
    */
    PSDClient.Builder(appId: "app-id").build().initialize()
    //asynchronous
    PSDClient.Builder(appId: "app-id").build().initialize{/* callback method here*/ }
```
### How to use
#### Serving
This is a simple example that just gets the text content served from PersadoAPI regardless and sets it as a value to a text view. In different content types the usage of the returned content might differ.
During initialization all campaigns that are bundled to the given app-id are stored in the application storage. You can access the storage as you can see in the example below in order to get campaign_identifier. 

```objective-c
    let campaignIdentifiers = PSDContent().getPSDResponse()?.variantResponseMap.keys
```
From Dictionary.Keys campaignIdentifiers (this value could be nil) you can select an identifier and find the touchpoints available for this.

```objective-c
   let touchpoints = PSDContent().getCampaignContent(campaignId:"campaign_identifier")?.touchpoints
``` 

Set content to text view example:

```objective-c
func setPersadoContent() -> Void {
    let touchpoint : TouchpointVariantResponse? =  PSDContent().getTouchpointContent(campaignId: "campaign_identifier", touchpointName: "name")
    if touchpoint != nil{
        self.content  = (touchpoint?.content)!
    }
}

//synchronized call the method after initialize method 
    PSDClient.Builder(appId: "your app-id").build().initialize()
    self.setPersadoContent()

//asynchronous call the method as a callback in initialization
    PSDClient.Builder(appId: "your app-id").build().initialize{
        self.setPersadoContent()
    }

```
#### Tracking

```kotlin
   /* Optional value in PSDTrack :
      * env : enum Environment (LOCAL, DEV, QA, QAAWS, STG, PROD) default value PROD.
        sets the PersadoAPI environment
     Parameters
     trackAction: enum TrackAction CLICK, CONVERT, VIEW)
     campaign_identifier: String 
    */
func track() -> Void {
  PSDTrack().track(action: .click, campaignId: "camapign_identifier")
  //with env
  PSDTrack().env(env: .local).track(action: .view, campaignId: "camapign_identifier")
}

//synchronized call the method after initialize method 
    PSDClient.Builder(appId: "app-id").build().initialize()
    self.track()

//asynchronous call the method as a callback in initialization
    PSDClient.Builder(appId: "app-id").build().initialize{
        self.track()
    }

```