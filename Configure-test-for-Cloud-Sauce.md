No changes to the existing test or ATD implementation. The only change you need to do is set username and password for cloud service as below

```
SAUCE_PASSWORD="apiKey" SAUCE_USERNAME="useremail" Platform=android/ios mvn clean -Dtest=Runner test
```

Capabilities for running only on Sauce cloud should look as below:

```
{
  "android": {
    "platformName": "Android",
    "automationName": "UIAutomator2",
    "appium:app": "storage:filename=storage:filename=VodQA.apk",
    "sauce:options": {
      "build": "appium-build-DN2YE",
      "name": "device-farm"
    }
  },
  "serverConfig": {
    "server": {
      "port": 31337,
      "use-plugins": ["device-farm"],
      "plugin": {
        "device-farm": {
          "platform": "android",
          "remote": [
            {
              "cloudName": "sauce",
              "url": "https://ondemand.eu-central-1.saucelabs.com/wd/hub",
              "devices": [
                {
                  "platformVersion": "12.0",
                  "deviceName": "Android GoogleAPI Emulator",
                  "platform": "android"
                }
              ]
            }
          ]
        }
      }
    }
  }
}
```