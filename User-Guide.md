Before we move on to APIs, we need to know the concepts behind the working of **digiTreck**.

### Project
  
In the digiTreck, a **project** is a collection of access keys, credentials and permissions about the application or applications you're working on that make use of digiTreck platform. The [dashboard](http://beta-dashboard.digitreck.com) is where you manage certain project tasks, such as generating creating Access Keys, enabling APIs, and managing team and billing information associated with your project.

To use digitreck APIs, project information contains API key(public key) and corresponding Private key(salt) which enables in request validation [(info)](https://github.com/digitreck/docs/wiki/Server)

### Access Keys

An Access key is a unique identifier that you generate using the dashboard. An Access Key can be used to identify a group of devices. Using an Access key does not require user action or consent. Access keys do not grant access to any account information, and are not used for authorisation.

An Access key defines the role of the device group in the application and helps in querying information regarding that group of device.

>   **Example**<br>
>   If your application has Consumer and Driver type devices, then you need to create 2 Access keys for both. <br>
>   Respective device keys will help you identify the type of devices.

### Device

Device signifies any mobile entity, whose location needs to be tracked. Devices upload their location and track other devices, using the **digiTreck SDK**.

> Currently, only Android SDK is available. <br>
> But we are working hard to bring you iOS and Windows SDK as soon as possible.

### Places

A Place is circular region around a geographical point (latitude, longitude) with given radius. digiTreck lets you add places from dashboard as well as digiTreck APIs. As soon as a device enters/exists a Place, event regarding this event will be generated, notifying the application about the state of device with respect to that specific place.

### Sessions

A Session is a relation between 2 or more devices which enables them to share their location among each other without any server intervention.