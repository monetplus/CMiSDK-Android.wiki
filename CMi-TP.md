CMi TP module is used by TPA to communicate CM (with integrated CMi CM module).
CMi SDK for Android is using URI request for communication with CM and applinks feature of Android.

## Sequence diagram
![sequence](https://github.com/monetplus/CMiSDK-Android/blob/master/docs/img/tp_seq.png "Sequence diagram")

## Request

To start CMi scenario, application should follow these steps:
1. create params for particular flow
2. serialize params to Map
3. combine known recipient URI with serialized params
4. open URI using call of OS

### Params Creation
First of all, TPA need to create instance of class that implements `Params` interface. Based on chosen CMi scenario, it can be one of `OauthParams`, `OpenIdConnectParams` or `TransactionParams`. For further details, refer to documentation of params classes.
```java
Params params = OauthParams.newInstance(...);
Params params = OpenIdConnectParams.newInstance(...);
Params params = TransactionParams.newInstance(...);
```

### Params Serialization
Created params instance need to be serialized to Map, so TPA can use it to create URI. TPA should use interface method `Params.getUrlData()` to get map instance.
```java
Map<String, String> urlData = params.getUrlData();
```

### Combining URI & Params
Before using map for URI creation, TPA should put additional values to map
```java
String trackingId = ; //generate tracking id
urlData[CMiConstants.FLOW_ID_HEADER] = trackingId;
urlData[CMiConstants.REDIRECT_URI] = <tpa_redirect_uri>;
```
where `<tpa_redirect_uri>` is URI used to deliver response to TPA and `<trackingId>` is log value used to match all calls among components.

For combining URI of CM with params, TPA should use CMi-Core module. For further details refer to its documentation.
```java
CMiUrl cmiUrl = new CMiUrl(<version>, <host>, <path>, urlData);
CMiUrlValidation validation = new CMiUrlValidation(...);
CMiUrlParser parser = new CMiUrlParser(validation ...);
Uri uri = parser.toUri(cmiUrl);
```
`<version>`, `<host>`, and `<path>` should be known to TPA as part of interface of CM.

### URI Openning
TPA should use resulting uri to open CM. It can be done by calling system method.
```java
startActivity(new Intent(Intent.ACTION_VIEW, uri));
```
After successful last step, OS will pass control to CM, which will guide user trough particular flow, create response and send it back to TPA.

## Response

OS will return control to TPA using Intent (specified in manifest). To process response from CMi scenario, application should follow these steps:
1. implement intent processing (with check for action and data)
2. validate, parse & deserialize received URI
3. create result from data in URI
4. process result

### App Delegate method
Android will pass Intent to application's activity with particular values in data.
```java
Intent intent = getIntent()
String appLinkAction = intent.getAction();
Uri appLinkData = intent.getData();
if (appLinkAction == null || !Intent.ACTION_VIEW.equals(appLinkAction) || appLinkData == null) {
	return false;
}
return handleCmiV4Request(appLinkData)
```

### Validation, Parsing, Deserialization
For validation and parsing URI, TPA should use CMi-Core module. For further details refer to its documentation.
```java
CMiUrlValidation validation = new CMiUrlValidation(...)
CMiUrlParser parser = new CMiUrlParser(validation ...)
boolean urlIsValid = parser.validate(uri)
if (!urlIsValid) {
	showInvalidUriError()
}
CMiUrl cmiUrl = parser.parse(uri)
```

### Result Creation
Data from validated and parsed URI can be used to create `CMiResult` instance. Particular type is determined by path in URI. The value will correspond to the one used in creation of URI with request (See above, marked as <tpa_redirect_uri>)
```java
switch (cmiUrl.getScenarioPath()) {
            case <redirLogin>:
                return new CMiLoginResult(cmiUrl.getData());
            case <redirTrx>:
                return new CMiTransactionResult(cmiUrl.getData());
            default:
                Logger.e(TAG, "Error in scenario path - unknown.");
                return null;
        }
```
where `<redirLogin>` is TPA's path for login scenario response and `<redirTrx>` is TPA's transaction scenario response.

### Result Processing
When processing the result, TPA should first check result code.
```swift
if result.getResult() != CMiResult.success {
    showErrorFromResult(result.getResult())
}
```
When scenario is successful, result may contain additional data in properties of `CMiLoginResult` or `CMiTransactionResult` instance.