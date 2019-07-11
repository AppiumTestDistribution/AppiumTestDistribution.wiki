## Requirements

* Genymotion Cloud SaaS - Register [here](https://genymotion.com/)

    ```python3 and pip3```

* Install pip3

* Install gmsaas

   ```pip3 install gmsaas```

## Configuration step

set the path to your Android SDK folder with:
```
gmsaas config set android-sdk-path <pathToThatFolder>
```


No changes to the existing test or ATD implementation. The only change you need to do is set username and password for cloud service as below

```
CLOUD_USER=browserstack_user CLOUD_KEY=browserstack_password Platform=android mvn clean -Dtest=Runner test
```

Capabilities for running only on GenyMotion cloud should look as below:
```
{
  "android": {
    "automationName": "UIAutomator2",
    "project": "ATD",
    "app": {
      "local": "https://github.com/shridharkalagi/AppiumSample/raw/master/VodQA.apk"
    },
    "noSign": true
  },
  "genycloud": {
    //you can get the udid/deviceName/osVersion by running gmsaas instances list
    "android": [
      {
        "udid": "107d757e-463a-4a18-8667-b8dec6e4c87e", 
        "deviceName": "Google Pixel",
        "osVersion": "9.0"
      },
      {
        "udid": "a59951f2-ed13-40f9-80b9-3ddceb3c89f5",
        "deviceName": "Google Nexus 6",
        "osVersion": "8.0"
      }
    ]
  },
  "hostMachines": [
    {
      "machineIP": "127.0.0.1",
      "appiumServerPath": "/usr/local/lib/node_modules/appium/build/lib/main.js"
    }
  ]
}

```