# UNDER CONSTRUCTION

# Creating a Chrome Extension

1. make a manifest.json file: 

```
{
    "name": "Getting Started Example",
    "version": "1.0",
    "description": "Build an Extension!",
    "manifest_version": 2
  }
```

This is a metadata file that contains basic properties of your extension. Including what you want the app to do and what permissions it requires.

Permissions: access to Chrome APIs determined by declared persmissions. Permissions are known strings that refer to Chrome API that grant access. This is listed in the manifest. Optional: for optional features. Many permissions automatically create warnings for the users. 

History API

```
    // required permissions
    "permissions": [
      "activeTab",
      "contextMenus",
      "storage"
    ],
    // optional permissions
    "optional_permissions": [
      "topSites",
      "http://www.developer.chrome.com/*"
    ],
```

2. Add folder directory holding manifest.json file to Chrome extensions settings
i. chrome://extensions

Chrome exposes some Javascript APIs that you can use to add functionality to chrome.


### Publishing

1. https://chrome.google.com/webstore/developer/dashboard
2. Click add new item
3. Compress app folder and upload it
4. Add info about your app + screenshots
5. Click publish changes
