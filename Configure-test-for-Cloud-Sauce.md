No changes to the existing test or ATD implementation. The only change you need to do is set username and password for cloud service as below

```
CLOUD_USER=sauceuser CLOUD_KEY=saucepassword Platform=android/ios/both mvn clean -Dtest=Runner test
```

Capabilities for running only on Sauce cloud should look as below:

```
{
  "android": {
    "automationName": "UIAutomator2",
    "app": {
      "local": "https://github.com/shridharkalagi/AppiumSample/raw/master/VodQA.apk"
    },
    "noSign": true
  },
  "iOS": {
    "platformName": "iOS",
    "app": {
      "simulator": "https://github.com/saikrishna321/AppiumTestDistribution/blob/master/VodQAReactNative.zip?raw=true"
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
    ],
    "iOS": [
      {
        "deviceName": "iPhone 7 Simulator",
        "osVersion": "12.2"
      }
    ]
  },
  "hostMachines": [
    {
      "isCloud": true,
      "machineIP": "ondemand.eu-central-1.saucelabs.com"
    }
  ]
}
```

Capabilities for running on Sauce cloud and locally connected devices should look as below:

```
{
  "android": {
    "automationName": "UIAutomator2",
    "app": {
      "local": "https://github.com/shridharkalagi/AppiumSample/raw/master/VodQA.apk"
    },
    "noSign": true
  },
  "iOS": {
    "platformName": "iOS",
    "app": {
      "simulator": "https://github.com/saikrishna321/AppiumTestDistribution/blob/master/VodQAReactNative.zip?raw=true"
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
    ],
    "iOS": [
      {
        "deviceName": "iPhone 7 Simulator",
        "osVersion": "12.2"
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