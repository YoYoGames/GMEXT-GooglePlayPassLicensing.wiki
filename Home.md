<a id="top"></a>

# **Home**

Google Play Pass is a subscription-based service offered by Google for Android devices that provides access to a collection of premium apps and games without ads or in-app purchases. With Google Play Pass, subscribers can download and use a wide range of apps and games, including popular titles such as Monument Valley, Stardew Valley, and Limbo, among others. The service is available for a monthly fee and includes a free trial period. Google Play Pass is designed to offer users an affordable and convenient way to discover and enjoy high-quality apps and games on their Android devices.

By using this extension, you can verify whether a particular user has subscribed to Google Play Pass.

## Functions

This module offers a collection of functions designed to address specific tasks and provide utilities for various purposes. Explore the available functions to make the most of the functionalities provided by this module.

* [GooglePlayPassLicensing_CheckLicense](home#googleplaypasslicensing_checklicense)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GooglePlayPassLicensing_CheckLicense

Use this function to check if the current user is licensed or not. If the user is not subscribed, a paywall will be shown so they can subscribe.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> GooglePlayPassLicensing_CheckLicense()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

Triggered if the user is subscribed to the play pass.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"GooglePlayPassLicensing"`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"LICENSED"`|

<br>

Triggered if the user is not subscribed to the play pass.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"GooglePlayPassLicensing"`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"NOT_LICENSED"`|
|value|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the paywall has been shown to the user or not|

<br>

Triggered if there was an error checking for the license.

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"GooglePlayPassLicensing"`|
|event|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The value `"ERROR"`|
|value|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

<br>