##  Getting Started

###1. Install the SDK

The fastest and easiest way to use **digiTreck** in your project is with Maven.

```gradle
apply plugin: 'com.android.application'
 
repositories
{
  jcenter()
  maven
  {
    url 'http://artifactory.digitreck.com:8081/artifactory/public'
  }
}
```



###2. Initialize the SDK

If you don't have a custom Application class, create one and specify the name in your AndroidManifest.xml as follows.

```xml
<application
  android:name=".MyApplication">
```

