This page contains information for setting up local Android environment for running automated tests against Android Emulators. You will find information for setting up latest appium with Base Android Emulator / Genymotion Emulator.

## Prerequisite
The example below will be done for windows machine but it is almost the same for other OS.
* Download and install latest jdk for your OS - [Download Link](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) 
* Download & Install latest node distribution for your OS - [Download Link] (https://nodejs.org/en/download/)
* Add npm and nodejs paths in your PATH environment variable.
* TBD

## Install Appium
Installing appium is really easy. You can find few examples below which could be useful in different situations
* Installing latest appium version in npm.
```bat
   # Open command prompt as admin user.
   npm install -g appium
```
* Install specific appium version from npm.
```bat
   # Open command prompt as admin user.
   npm install -g appium@1.6.3
```

Once appium is installed we have to install other dependencies which are needed in order to run the tests:
* Install appium-doctor
```bat
   npm install -g appium-doctor
```
* Execute appium-doctor
```bat
   appium-doctor --android
```

It is recommended to run appium-doctor once it is installed in order to see what is left in terms of environment setup

## Starting Appium
In order to start appium you can run the command below. It will start appium and it will listen for request on http://0.0.0.0:4723/wd/hub url. Basically it will start appium with all default options / configs. 
```bat
   appium
```

## Prepare minimum capabilities for running the test
As you can see from the examples above the minimim capabilities that you need to provide are:
* PLATFORM_NAME - it should be Android
* PLATFORM_VERSION - this is the Android Emulator OS version that you want to execute. 
* DEVICE_NAME - this is the name of the device that you want to start. 
<ul> <li> Genymotion Emulator - you should set the name of the emulator Samsung Galaxy S7 </li>
<li> AVD emulator - you should set Android Emulator </li></ul>
* BROWSER_NAME - it should be Chrome / Browser
<ul> <li> Chrome - it is used to start chrome browser on the emulator. If Chrome is not installed on the emulator it will fail </li>
<li> Browser - it is used to start native android browser. If it is not installed (for example 7.* versions) it will fail </li></ul>


Below you can see two examples with Genymotion emulator and AVD emulator.

If you want to run it against native android browser just change the commented lines from the examples below
```java
//        capabilities.setCapability(MobileCapabilityType.BROWSER_NAME, "Chrome");
        capabilities.setCapability(MobileCapabilityType.BROWSER_NAME, "Browser");
```

### Genymotion emulator
```java
    private DesiredCapabilities getGenymotionCapabilities(){
        DesiredCapabilities capabilities = new DesiredCapabilities().android();
        capabilities.setCapability(MobileCapabilityType.PLATFORM_NAME, "Android");
        capabilities.setCapability(MobileCapabilityType.PLATFORM_VERSION, "6.0");
        capabilities.setCapability(MobileCapabilityType.DEVICE_NAME, "Samsung Galaxy S7");
        capabilities.setCapability(MobileCapabilityType.BROWSER_NAME, "Chrome");
//        capabilities.setCapability(MobileCapabilityType.BROWSER_NAME, "Browser");
        capabilities.setCapability(MobileCapabilityType.PLATFORM, Platform.ANDROID);
        capabilities.setCapability("fastReset", true);
        ChromeOptions options = new ChromeOptions();
        options.addArguments("ignore-certificate-errors");
        options.addArguments("disable-translate");
        capabilities.setCapability(ChromeOptions.CAPABILITY, options);

        return capabilities;
    }
```

If you want to run a test you can do this:
```java
    public void appiumGenymotionExample() throws Exception {
        DesiredCapabilities capabilities = getGenymotionCapabilities();
        WebDriver webDriver = new IOSDriver(new URL("http://localhost:4723/wd/hub"),
                                              capabilities);
        webDriver.get("http://detectmybrowser.com/");
    }
```


### AVD emulator
```java
    private DesiredCapabilities getAVDCapabilities(){
        DesiredCapabilities capabilities = new DesiredCapabilities().android();
        capabilities.setCapability(MobileCapabilityType.PLATFORM_NAME, "Android");
        capabilities.setCapability(MobileCapabilityType.PLATFORM_VERSION, "6.0");
        capabilities.setCapability(MobileCapabilityType.DEVICE_NAME, "Android Emulator");
        capabilities.setCapability(MobileCapabilityType.BROWSER_NAME, "Chrome");
//        capabilities.setCapability(MobileCapabilityType.BROWSER_NAME, "Browser");
        capabilities.setCapability(MobileCapabilityType.PLATFORM, Platform.ANDROID);
        capabilities.setCapability("fastReset", true);
        ChromeOptions options = new ChromeOptions();
        options.addArguments("ignore-certificate-errors");
        options.addArguments("disable-translate");
        capabilities.setCapability(ChromeOptions.CAPABILITY, options);

        return capabilities;
    }
```

If you want to run a test you can do this:
```java
    public void appiumAVDExample() throws Exception {
        DesiredCapabilities capabilities = getAVDCapabilities();
        WebDriver webDriver = new IOSDriver(new URL("http://localhost:4723/wd/hub"),
                                              capabilities);
        webDriver.get("http://detectmybrowser.com/");
    }
```

### Useful Links
* http://appium.io/slate/en/master/?java#
* https://github.com/appium/appium




