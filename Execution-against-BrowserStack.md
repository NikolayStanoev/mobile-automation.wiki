# How to run Tests against BrowserStack environment

## Prerequisite
* Create BrowserStack account or use an existing one.
* Login in that account and get the following information - username / automate_key. That information can be found in [Java Example](https://www.browserstack.com/automate/java)

## BrowserStack Access URL
You can use the code below which will return BrowserStack url (just replace username / automate_key with real values):
```java
    private String getBrowserStackHubUrl(){
        String server = "hub-cloud.browserstack.com";
        String user = "username";
        String key = "automate_key";
        return "http://"+user+":"+key+"@"+server+"/wd/hub";
    }
```

## Prepare minimum capabilities for running the test

### iOS example
```java
    private DesiredCapabilities getBrowserStackIPhoneCapabilities(){
        DesiredCapabilities capabilities = new DesiredCapabilities();
        capabilities.setCapability("os", "ios");
        capabilities.setCapability("browser", "iPhone");
        capabilities.setCapability("device", "iPhone 6S Plus");
        capabilities.setCapability("version", "9.1");
        capabilities.setCapability("browserstack.debug", "true"); 
        return capabilities;
    }
```

### Android example
```java
    private DesiredCapabilities getBrowserStackAndroidCapabilities(){
        DesiredCapabilities capabilities = new DesiredCapabilities();
        capabilities.setCapability("os", "android");
        capabilities.setCapability("browser", "Android");
        capabilities.setCapability("device", "Google Nexus 5");
        capabilities.setCapability("version", "5");
        capabilities.setCapability("browserstack.debug", "true");
        return capabilities;
    }
```

### Notes
* capabilities.setCapability("browserstack.debug", "true"); - this is not really needed but when you run the tests for first time it is quite useful.
* Latest state for the information above can be found in [BrowserStack Wiki](https://www.browserstack.com/automate/java)
* BrowserStack documentation is really good and you can use it always as reference.
* Before decide using BrowserStack as your primary option check the following things
** Pricing - is it ok for you / your company
** iOS / Android OS Version which are supported for automated testing
** Mobile Browser Version

