This will provide the first initial steps to connect to Pieces OS and serve the Pieces Copilot from a localhost port. You can then use this port to open the Copilot in any browser, webview, or iframe.

## 1. Install Pieces OS
* On macOS & Windows, Pieces OS will be running on localhost:1000
* On Linux, Pieces OS will be running on localhost:5323

> After installation, ensure Pieces OS is running.

## 2. Establish a connection between the plugin environment and Pieces OS. 

```javascript
async function connectToPiecesOS(port) {
  const endpoint = `http://localhost:${port}/connect`;
  const seededApplication = {
    application: {
      // Ask the Pieces Team for all available ApplicationNameEnum values.
      name: 'OPEN_SOURCE',
      version: '0.0.1',
      platform: 'MACOS' | 'WINDOWS' | 'LINUX',
    },
  };

  try {
    const response = await fetch(endpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(seededApplication),
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const application = await response.json();
    return application;
  } catch (error) {
    console.error('Error:', error);
    throw error;
  }
}
```

## 3. Serve the Pieces OS Copilot & Retrieve the localhost port:

```javascript
// Requires the `Application` object returned from the `/connect` API above.
async function getCopilotURLFromPiecesOS(port, application) {
  const endpoint = `http://localhost:${port}/os/applet/launch`;
  const data = {
    inactiveOSServerApplet: {
      type: 'Copilot',
      parent: application,
    },
  };

  try {
    const response = await fetch(endpoint, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(data),
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const copilotPort = await response.json();
    return copilotPort;
  } catch (error) {
    console.error('Error:', error);
    throw error;
  }
}
```

Once you have the server URL where the Copilot is hosted, you can open up a native webview within your host plugin, and set the URL to where the Copilot is hosted.

```javascript
const fullCopilotURL = new URL(`http://localhost:${copilotPort}`);
```

## 4. Adding Query Params to the Copilot URL

Query params are utilized to allow an extension to declare specific behaviors by the Copilot, as well as to improve the user experience.

The simplest query param is 'application', this param is used simply to notify the Copilot which app it is running in.

```javascript
fullCopilotURL.searchParams.append('application', JSON.stringify(await connectToPiecesOS()));
```

Another query param that is present is 'state'. This query param is simply attaching the JSON string that the Copilot gives the integration within the 'persistState' callback, which we will outline later in the message passing documentation.

```javascript
fullCopilotURL.searchParams.append('state', getCopilotState()); // getCopilotState is something you need to implement, this will return the JSON string that the Copilot gives you in the 'persistState' callback. As named, it should be persistent through Copilot sessions.
```

The Copilot also uses a query parameter for an extension to declare what theme the user is using. This allows for the Copilot to hopefully blend into the user's code editor.

Each theme color should be passed to the Copilot as an [argb integer] (https://learn.microsoft.com/en-us/windows/win32/api/gdipluscolor/nf-gdipluscolor-color-color(argb)). Here is the JSON structure for the theme object:
```json
    {
        // True if this theme is a Dark theme. Otherwise false.
        darkMode: boolean,

        // Represents the main background of the application (like a 'Window' color in Windows OS).
        scaffoldBackgroundColor: <argb int>,

        // Primary font color.
        // Ex: In Copilot Webview primary is white for dark mode and black for light mode.
        primary: <argb int>,

        // Secondary color used as backgrounds, inverted coloring, etc..
        secondary: <argb int>,

        // Corresponds to the 'light grey' text in the desktop copilot.
        onPrimary: <argb int>,

        // Similar to onPrimary.
        // Note: this is not used much in the Copilot Webview.
        onSecondary: <argb int>,

        // A fainter version of the scaffold color.
        // Represents borders, hovers
        primaryContainer: <argb int>,

        // The background color of something like a card or list item that sits on the scaffold.
        surface: <argb int>,

        // Usually the same as 'Primary'
        onSurface: <argb int>,


        error: <argb int>,
        onError: <argb int>
    }
```

```javscript
const theme = getTheme(); // implement `getTheme` to return the JSON structure outlined above
fullCopilotURL.searchParams.append('theme', JSON.stringify(theme));
```