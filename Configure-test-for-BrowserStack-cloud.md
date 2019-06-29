No changes to the existing test or ATD implementation. The only change you need to do is set username and password for cloud service as below

```
CLOUD_USER=browserstack_user CLOUD_KEY=browserstack_password mvn clean -Dtest=Runner test
```

Capabilities for running only on BrowserStack cloud should look as below:

```
{
  "android": {
    "automationName": "UIAutomator2",
    "project": "ATD",
    "app": {
      "local": "https://github.com/shridharkalagi/AppiumSample/raw/master/VodQA.apk",
      "cloud": "bs://c45ee418d63142cea1f288e561fc970cf05a5a7d"
    },
    "noSign": true
  },
  "iOS": {
    "platformName": "iOS",
    "app": {
      "simulator": "https://github.com/saikrishna321/AppiumTestDistribution/blob/master/VodQAReactNative.zip?raw=true",
      "cloud": "bs://c45ee418d63142cea1f288e561fc970cf05a5a7d"
    },
    "deviceName": "iPhone",
    "wdaLaunchTimeout": 80000,
    "wdaConnectionTimeout": 80000,
    "preventWDAAttachments": true,
    "clearSystemFiles": true,
    "shouldUseSingletonTestManager": false,
    "simpleIsVisibleCheck": true,
    "maxTypingFrequency": 10
  },
  "cloud": {
    "android": [
      {
        "deviceName": "Google Pixel 3 XL",
        "osVersion": "9.0"
      },
      {
        "deviceName": "Samsung Galaxy S9 Plus",
        "osVersion": "9.0"
      }
    ]
  },
  "hostMachines": [
    {
      "isCloud": true,
      "machineIP": "hub-cloud.browserstack.com"
    }
  ]
}
```

Capabilities for running on BrowserStack cloud and locally connected devices should look as below:

```
{
  "android": {
    "automationName": "UIAutomator2",
    "app": {
      "local": "https://github.com/shridharkalagi/AppiumSample/raw/master/VodQA.apk",
      "cloud": "bs://c45ee418d63142cea1f288e561fc970cf05a5a7d"
    },
    "noSign": true
  },
  "iOS": {
    "platformName": "iOS",
    "app": {
      "simulator": "https://github.com/saikrishna321/AppiumTestDistribution/blob/master/VodQAReactNative.zip?raw=true",
      "cloud": "bs://c45ee418d63142cea1f288e561fc970cf05a5a7d"
    },
    "deviceName": "iPhone",
    "wdaLaunchTimeout": 80000,
    "wdaConnectionTimeout": 80000,
    "preventWDAAttachments": true,
    "clearSystemFiles": true,
    "shouldUseSingletonTestManager": false,
    "simpleIsVisibleCheck": true,
    "maxTypingFrequency": 10
  },
  "cloud": {
    "android": [
      {
        "deviceName": "GalaxyS7FHDGoogleAPI",
        "osVersion": "8.1"
      },
      {
        "deviceName": "GalaxyS7FHDGoogleAPI",
        "osVersion": "8.1"
      }
    ]
  },
  "hostMachines": [
    {
      "isCloud": true,
      "machineIP": "ondemand.eu-central-1.saucelabs.com"
    },
    {
      "machineIP": "127.0.0.1",
      "appiumServerPath": "/usr/local/lib/node_modules/appium/build/lib/main.js",
      "simulators": [
        {
          "deviceName": "iPhone 6",
          "OS": "12.1"
        }
      ]
    }
  ]
}
```