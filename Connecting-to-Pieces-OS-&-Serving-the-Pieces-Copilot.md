# How to connect to Pieces OS & serve the Pieces Copilot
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
const fullCopilotURL = `http://localhost:${copilotPort}`;
```