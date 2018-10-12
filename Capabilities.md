## CAPABILITIES

* In order to test on a real iOS device change the simulator capability on the capabilities file to device, both can be used to run in real devices and simulators.
```
    "app": {
        "device": "/Users/qh/Documents/AppiumTestDistribution/App.ipa",
        "simulator": "/Users/qh/Documents/AppiumTestDistribution/App.app"
    }
```
* Capabilities can also be added to drivers like this:
```
    "chromedriverExecutableDir": "path/to/chromedrivers",
    "nativeWebScreenshot": true,
    "fullReset":false,
    "noReset":true,
```
* The chromedriverExecutableDir can be used, from appium 1.8 up, as a collection of chrome driver version and appium itself will choose which one to use.

## Hostmachine node is mandatory

```
"hostMachines": [
    {
      "machineIP": "127.0.0.1",
      "simulators": [
        {
          "deviceName": "iPhone 6",
          "OS": "11.4"
        }
      ]
    }
  ]
```

If you have appium installed from master you can add custom appium path to each hostMachine node 

```
"hostMachines": [
    {
      "machineIP": "127.0.0.1",
      "appiumServerPath": "/usr/local/lib/node_modules/appium/build/lib/main.js",
      "simulators": [
        {
          "deviceName": "iPhone 6",
          "OS": "11.4"
        }
      ]
    }
  ]
```

If you are running only on android you can ignore the simulators array under hostMachines

```
"hostMachines": [
    {
      "machineIP": "127.0.0.1",
      "appiumServerPath": "/usr/local/lib/node_modules/appium/build/lib/main.js",
    }
  ]
```