## Prerequisite
* Create Sauce Labs account or use an existing one.
* Login in that account and get the following information - username / access_key. You can get this information from [Sauce Labs User Settings](https://saucelabs.com/beta/user-settings)
* Download Sauce Connect - this is a Sauce Labs executable which will make a tunnel between your machine and Sauce Labs environment. You can find more information for Sauce Connect (and download it) from [here](https://wiki.saucelabs.com/display/DOCS/Sauce+Connect+Best+Practices). Keep in mind that you will need different file to download depending on your OS from where you want to start Sauce Connect.
* Start Sauce Connect - you can simply run the following command from bin folder of the downloaded zip file (just replace username / access+key with your values):
```bat
    sc -u username -k access_key
``` 

## BrowserStack Access URL
You can use the code below which will return BrowserStack url (just replace username / access_key with real values):
```java
    private String getSauceLabsHubUrl() {
        String user = "username";
        String key = "access_key";
        return "https://"+user+":"+key+"@ondemand.saucelabs.com:443/wd/hub";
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
    private DesiredCapabilities getSauceLabsAndroidCapabilities() {
        DesiredCapabilities capabilities = new DesiredCapabilities().android();
        capabilities.setCapability("appiumVersion", "1.5.3");
        capabilities.setCapability("deviceName","Google Nexus 7C Emulator");
        capabilities.setCapability("deviceOrientation", "portrait");
        capabilities.setCapability("browserName", "Browser");
        capabilities.setCapability("platformVersion", "4.4");
        capabilities.setCapability("platformName","Android");
        return capabilities;
    }
```

### Notes
* capabilities.setCapability("browserstack.debug", "true"); - this is not really needed but when you run the tests for first time it is quite useful.
* Latest state for the information above can be found in [BrowserStack Wiki](https://www.browserstack.com/automate/java)
* BrowserStack documentation is really good and you can use it always as reference.
* Before decide using BrowserStack as your primary option check the following things (Pricing / iOS & Android OS Supported Versions for automated testing / Mobile Browser Version). 

