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
    const response = await fetch(endpoint, { // also present as connectorApi.connect within the generated SDK's https://github.com/pieces-app/pieces-os-client-sdk-for-typescript/blob/main/core/apis/ConnectorApi.ts#L103
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(seededApplication),
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    const context = await response.json();
    return context;
  } catch (error) {
    console.error('Error:', error);
    throw error;
  }
}
```

Occasionally we will release changes that are breaking to Pieces OS and the Copilot.

These changes are typically contained within new major Pieces OS versions (as of writing we are on 10.x.x)

Because of this, it's useful to the UX to include some version gates prior to starting the Copilot.

```typescript
import * as semver from 'semver'; // at Pieces we use semantic versioning: https://semver.org/

const maxVersion = 11.0.0;
const minVersion = 10.1.8;

const version = await fetch('http://localhost:1000/.well-known/version') // also present as WellKnownApi.getWellknownVersion in the generated SDK's https://github.com/pieces-app/pieces-os-client-sdk-for-typescript/blob/main/core/apis/WellKnownApi.ts#L112
  .then((res) => res.text())
  .catch(() => null);

if (!version) return; // Pieces OS is likely not running if this request fails

if (semver.gte(version, maxVersion)) {
  // the integration needs to be updated in order to make sure the breaking changes are accounted for
}

if (semver.lt(version, minVersion)) {
  // Pieces OS needs to be updated to make sure the breaking changes are accounted for
}
```

In the event that the users's Pieces OS version is not compatible with the version of the extension they have installed, they must either update the extension or Pieces OS prior to utilizing the Copilot.

## 3. Serve the Pieces OS Copilot & Retrieve the localhost port:

```javascript
// Requires the `Application` object returned from the `/connect` API above. The `/connect` call will return a `Context` object where `application` is a property of that object.
async function getCopilotURLFromPiecesOS(port, application) {
  const endpoint = `http://localhost:${port}/os/applet/launch`;
  const data = {
    inactiveOSServerApplet: {
      type: 'COPILOT',
      parent: application,
    },
  };

  try {
    const response = await fetch(endpoint, { // also present as osApi.osAppletLaunch within the generated SDK's https://github.com/pieces-app/pieces-os-client-sdk-for-typescript/blob/main/core/apis/OSApi.ts#L183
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

### 'application' query param
The simplest query param is 'application', this param is used simply to notify the Copilot which app it is running in.

```javascript
fullCopilotURL.searchParams.append('application', JSON.stringify(await connectToPiecesOS())); // example of connectToPiecesOS is shown above
```

### 'state' query param

Another query param that is present is 'state'. This query param is simply attaching the JSON string that the Copilot gives the integration within the 'persistState' callback, which we will outline later in the message passing documentation.

```javascript
fullCopilotURL.searchParams.append('state', getCopilotState()); // getCopilotState is something you need to implement, this will return the JSON string that the Copilot gives you in the 'persistState' callback. As named, it should be persistent through Copilot sessions.
```

### 'theme' query param

The Copilot also uses a query parameter for an extension to declare what theme the user is using. This allows for the Copilot to hopefully blend into the user's code editor.

Each theme color should be passed to the Copilot as an [argb integer](https://learn.microsoft.com/en-us/windows/win32/api/gdipluscolor/nf-gdipluscolor-color-color(argb)). Here is the JSON structure for the theme object:
```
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
Attach the 'theme' query param like so:
```javascript
const theme = getTheme(); // implement `getTheme` to return the JSON structure outlined above
fullCopilotURL.searchParams.append('theme', JSON.stringify(theme));
```

If you would like to convert CSS color strings to an argb format, you can use this code:

<details>
<summary> Code snippet to convert CSS color string to ARGB integers </summary>

```typescript

import rgba from 'color-rgba';

function evaluateCalcExpression(expression: string): string {
	// Remove "calc(" and ")" and replace percentage values
	let sanitizedExpression = expression.replace(/calc\(|\)/g, '');

	if (sanitizedExpression.contains('%')) {
		sanitizedExpression = sanitizedExpression.replace('%', '');
		const res = Math.round(evaluate(sanitizedExpression));
		return res + '%';
	} else {
		return Math.round(evaluate(sanitizedExpression)).toString();
	}
}

function evaluateCalcInColorString(colorString: string): string {
	// Regular expression to match calc expressions
	const calcRegex = /calc\(([^)]+)\)/g;
	// Find all calc expressions in the string
	const matches = colorString.match(calcRegex);

	if (!matches) return colorString; // No calc expressions found

	let evaluatedColorString = colorString;

	matches.forEach((match) => {
		const evaluatedValue = evaluateCalcExpression(match);
		evaluatedColorString = evaluatedColorString.replace(
			match,
			evaluatedValue.toString()
		);
	});

	return evaluatedColorString;
}

export default function cssColorToArgb(color: string) {
	function rgbaToArgb(r: number, g: number, b: number, a: number): number {
		// Ensure the values are within the correct range
		r = Math.max(0, Math.min(255, r));
		g = Math.max(0, Math.min(255, g));
		b = Math.max(0, Math.min(255, b));
		a = Math.max(0, Math.min(255));

		// Combine the values into a single 32-bit integer
		const argb = (a << 24) | (r << 16) | (g << 8) | b;
		return argb;
	}

	const noCalc = evaluateCalcInColorString(color).replace(/[\n]+/g, ''); // Replace all whitespace characters (including spaces and newlines) globally

	const rgbaValues = rgba(noCalc);
	for (let i = 0; i < rgbaValues.length; i++) {
		if (i === 3) {
			rgbaValues[i] = Math.round(rgbaValues[i]! * 255);
		} else {
			rgbaValues[i] = Math.round(rgbaValues[i]);
		}
	}

	if (!rgbaValues.length) throw new Error('unsupported color ' + color);

	return rgbaToArgb(rgbaValues[0], rgbaValues[1], rgbaValues[2], rgbaValues[3]);
}

```
</details>


### 'capabilities' query param

The capabilities query param is how the extension declares what capabilities should be present within the Copilot. This is important as it tells the Copilot which features should be present, for example inserting code at the cursor. The capabilities query param is defined as an integer that utilizes bit flags. [Here is a good source that explains bit flags.](https://docs.rs/bitflags/latest/bitflags/)

It's important to note that each of these capabilities correspond to a type of message that the Copilot will be sending to the integration in order to utilize the feature (or vice versa). These messages will be outlined in the next section of this document.

| Enum   | description |int    | binary  |
| ---    | ---         | ---   | ---     |
|insertAtCursor|Insert text within the current editor at the cursor position|1|0000_0001|
|askCopilot|Ask the copilot a question. Possibly relevant to a given selection|2|0000_0010|
|acceptChanges|Accept the copilot's suggested generated code and replace the existing range|4|0000_0100|
|displayNotification|Display a notification to the user|8|0000_1000|
|persistState|Save the CopilotState information.|16|0001_0000|
|previewAsset|Preview a given asset in Markdown|32|0010_0000|
|openSettings|Open the general settings menu for the given extension|64|0100_0000|
|searchAssets|Open the general settings menu for the given extension|128|1000_0000|
|launchPos|The integration can launch Pieces OS|256|0000_0001 << 8|
|installPos|The integration can install Pieces OS|512|0000_0010 << 8|
|corsProxy|The integration can serve as a cors proxy, allowing the Copilot to fetch websites|1024|0000_0100 << 8|
|setTheme|The integration can set the theme when it changes|2048|0000_1000 << 8|
|addToContext|The integration can add some context to the current conversation|4096|0001_0000 << 8|
|copyToClipboard|The integration must override `window.navigator.clipboard.write`|8192|0010_0000 << 8|
|loaded|The integration needs to await the Copilot initialization|16384|0100_0000 << 8|
|pasteFromClipboard|The integration must override `window.navigator.clipboard.read`|32768|1000_0000 << 8|

Example:
If the integration can 'insertAtCursor' and 'askCopilot', the 'capabilities' query parameter would be 'capabilities=3'

<details>
<summary> Copilot capabilities bitflags example code </summary>

```typescript
export enum CopilotCapabilities {
  insertAtCursor =        0b0000_0001, // 1
  askCopilot =            0b0000_0010, // 2
  acceptChanges =         0b0000_0100, // 4
  displayNotification =   0b0000_1000, // 8
  persistState =          0b0001_0000, // 16
  previewAsset =          0b0010_0000, // 32
  openSettings =          0b0100_0000, // 64
  searchAssets =          0b1000_0000, // 128
  launchPos =             0b0000_0001 << 8, // 256
  installPos =            0b0000_0010 << 8, // 512
  corsProxy =             0b0000_0100 << 8, // 1024
  setTheme =              0b0000_1000 << 8, // 2048
  addToContext =          0b0001_0000 << 8, // 4092
  copyToClipboard =       0b0010_0000 << 8, // 8192
  loaded =                0b0100_0000 << 8, // 16384
  pasteFromClipboard =    0b1000_0000 << 8, // 32768
}

url.searchParams.append(
    'capabilities',
    (
      CopilotCapabilities.insertAtCursor |
      CopilotCapabilities.askCopilot |
      CopilotCapabilities.acceptChanges |
      CopilotCapabilities.displayNotification |
      CopilotCapabilities.persistState |
      CopilotCapabilities.previewAsset |
      CopilotCapabilities.openSettings |
      CopilotCapabilities.launchPos |
      CopilotCapabilities.installPos |
      CopilotCapabilities.corsProxy |
      CopilotCapabilities.setTheme |
      CopilotCapabilities.addToContext |
      CopilotCapabilities.copyToClipboard |
      CopilotCapabilities.loaded |
      CopilotCapabilities.pasteFromClipboard
    ).toString()
  );
```

</details>

## 5. Message passing

The Copilot utilizes the message passing paradigm in order to facilitate communication between it and the specific integration.

Each message is a JSON object that has 3 properties: `type`, `destination`, and `data`. The `type` property declares which kind of message it is. The `destination` property declares where the message's destination is, either 'extension' or 'webview'. A destination of 'webview' means the message should be handled by the Copilot itself, and a destination of 'extension' means the integration should be handling the message. The `data` property declares whatever special data needs to be passed along with the message.

It's important to note that in order to get the Copilot webview to post certain messages to the extension, i.e 'insertAtCursor', the extension must declare via its capabilities bitflags that it is capable of doing so.

```javascript
window.addEventListener('message', (event) => {
  if (event.data.destination === 'webview') return; // the message is meant for the webview, these will be handled by the Copilot
  handleExtensionMessage(event); // implement `handleExtensionMessage` to handle the messages to the extension
});
```

### 'insertAtCursor' message type

This message will be passed from the Copilot to the extension in order to insert some code at the user's cursor. (as a result of the user clicking the 'Insert at Cursor' button.)

Example message:
```typescript
type insertAtCursorMsg = {
  type: "insertAtCursor",
  destination: "extension",
  data: string, // this is the code that will be inserted at the cursor
}
```

### 'askCopilot' message type

This message is used by the integration in order to ask the copilot something. Included in this message is the query, context, and other information that is necessary to perform the query.

One example of using this message type in an existing integration is in VS Code: highlight some code, right click, select Pieces > Ask Copilot, enter a query, and hit enter

Example message:
```typescript
type askCopilotMsg = {
  type: "askCopilot",
  destination: "webview",
  data: {
    query: string, // the user's query
    conversation?: string // the conversation id to use
    snippet?: {id: string} // the snippet to use as context
    relevant?: {
      text: string, // code that is relevant to the question, i.e the user's selection
      extension?: ClassificationSpecificEnum // the specific programming language of the relevant snippet -> https://github.com/pieces-app/pieces-os-client-sdk-for-typescript/blob/main/core/models/ClassificationSpecificEnum.ts
      filePath?: string // the file path of the relevant snippet
    },
    pipeline?: QGPTPromptPipeline // the specific prompt pipeline to use, we have multiple pipelines available that are both conversational and task oriented -> https://github.com/pieces-app/pieces-os-client-sdk-for-typescript/blob/main/core/models/QGPTPromptPipeline.ts
    replaceable?: { // if you would like to use the 'accept changes' feature with this message, include this. this is used whenever copilot is specifically modifying code that is present in the user's project, i.e: adding comments to code
      filePath: string, // the filepath of the code to replace
      rangeToReplace: { // this is the location in the file to replace with the generated code, it's important to note that the Copilot will send back the exact structure given to it within the 'acceptChanges' callback
        start: Map, // the start position of the range to replace
        end: Map, // the ending position of the range to replace
        specifiedLength?: number // the specified length of the range to replace
      }
    },
    files?: { // specified files to use as context
      parent?: string, // the parent folder of the files
      paths: Array<string> // the list of absolute file paths to use as context (not folders)
    }
  }
}
```

### 'acceptChanges' message type

This message is sent from the Copilot to the Extension when the user clicks on the 'accept changes' button. It's important to note that this button will only show up if a 'replaceable' is included in the 'askCopilot' message to the Copilot.


```typescript
type acceptChangesMsg = {
  type: "acceptChanges",
  destination: "extension",
  data: {
    range: { // this range should be the exact same 'rangeToReplace' that was included in the 'askCopilot' message to the Copilot
      start: Map,
      end: Map,
      specifiedLength?: number
    },
    filePath: string, // the 'filePath' that was specified in the replaceable in the 'askCopilot' message to the Copilot
    text: string // the text to replace in the given file location specified in this message
  }
}
```

### 'displayNotification' message type

This message is sent from the Copilot to the extension in order to display a notification

One scenario when this message is fired is when you click on the 'share' button on a code block in the copilot

Example message:
```typescript
/**
 * These notification action types are set up this way to be scalable.
 * 
 * Currently we only support the 'open_link' notification action
 * 
 * An example 'OPEN_LINK' notification action will have the following JSON structure:
 * 
 * {
 *   type: "OPEN_LINK",
 *   title: string,
 *   params: {
 *     url: string
 *   }
 * }
 **/
enum NotificationActionTypeEnum {
  OPEN_LINK = 'OPEN_LINK',
}

type NotificationActionTypeToParams = {
  [NotificationActionTypeEnum.OPEN_LINK]: { url: string };
};

type NotificationAction<T extends NotificationActionTypeEnum> = {
  type: T;
  params: NotificationActionTypeToParams[T];
  title: string;
};

type displayNotificationMsg = {
  type: "displayNotification",
  destination: "extension",
  data: {
    type: "success" | "warning" | "error", // the type of notification
    message: string, // the message to display
    title: string, // the title of the notification
    actions: NotificationAction<NotificationActionTypeEnum>[] // action buttons to display within the notification, i.e: a button that opens a documentation website
  }
}
```

### 'persistState' message type

This message is passed from the Copilot to the Extension in order to update the persisted data.

The data that is passed in along with this should be used as the ['state' query param](#state-query-param) in future sessions of the copilot

As a note, it's possible to get many 'persistState' messages in a short time frame. Because of this, you should probably debounce the writing of the persistent state.

This message is fired whenever an action happens within the Copilot that changes the persisted state i.e: selecting a different LLM

Example of saving the state with debouncing:
```typescript
let timeoutId: NodeJS.Timeout | undefined = undefined;
window.addEventListener('message', (e) => {
    if (e.data.type === 'persistState') {
    clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      saveState(e.data.data); // implement the saveState method that will store the Copilot persistent state for retrieval on future sessions of the Copilot via the 'state' query param
    }, 200)
  }
});
```

Example message:
```typescript
type persistStateMsg = {
  type: "persistState",
  destination: "extension",
  data: string // JSON string containing the state that should be persisted
}
```

### 'previewAsset' message type

This message is passed from the Copilot to the extension in order to open a saved snippet

This message is fired when you click on the 'view material' button that is present on a code block after saving it to Pieces in the Copilot

Example message:
```typescript
type previewAssetMsg = {
  type: "previewAsset",
  destination: "extension",
  data: string // the assetId to preview
}
```

### 'openSettings' message type

This message is passed from the Copilot to the extension in order to open Pieces Extension settings within the editor

This message is fired when you click on the 'settings' button in the bottom right of the conversation list in the Copilot

Example message:
```typescript
// this msg does not have any "data" property as no information is needed other than the type of message
type openSettingsMsg = {
  type: "openSettings",
  destination: "extension"
}
```

### 'searchAssets' message type

This message is passed form the Copilot to the extension in order to open a 'search assets' feature with a specified query.

This message is fired when you click on the 'find similar snippets' button on a code block in the Copilot.

Example message:

```typescript
type searchAssetsMsg = {
  type: "searchAssets",
  destination: "extension",
  data: string // the search query to put in the assets search bar
}
```

### 'launchPos' message type

This message is passed from the Copilot to the extension in order to launch Pieces OS

One simple way to open Pieces OS from a frontend or backend environment is to simply open the `pieces://launch` deeplink URI.

As a small note, it's not important to implement this as Pieces OS will need to be running to have the Copilot opened in the first place, there will be further notes about this lower in this document.

Example Message:
```typescript
type launchPosMessage = {
  type: "launchPos",
  destination: "extension"
}
```

### 'installPos' message type

This message is passed from the Copilot to the extension in order to install Pieces.

Similar to the 'launchPos' message type, this one is not important to implement as the Copilot cannot even start running prior to installation of Pieces OS.

How to install Pieces OS on macOS, linux and windows via CLI commands:

MacOS:
```bash
PKG_URL="https://builds.pieces.app/stages/production/macos_packaging/pkg-pos-launch-only${arch === 'arm64' ? '-arm64' : ''}/download"
TMP_PKG_PATH="/tmp/Pieces-OS-Launch.pkg"
echo "Downloading Pieces OS .pkg file from $PKG_URL..."
curl -L "$PKG_URL" -o "$TMP_PKG_PATH"
if [ -f "$TMP_PKG_PATH" ]; then
    echo "Pieces OS Download successful, installing the package..."
    open "$TMP_PKG_PATH"
    echo "Pieces OS Installation complete."
else
    echo "Failed to download and install Pieces OS."
fi
```

Windows:
```powershell
Add-AppxPackage -Appinstaller https://builds.pieces.app/stages/production/appinstaller/os_server.appinstaller -ErrorAction Stop -Verbose ; Start-Process shell:appsFolder\\com.MeshIntelligentTechnologi.PiecesOS_84gz00a5z79wr!osserver'
```

Linux:
```bash
# only ubuntu based Linux distros are supported
sudo snap install pieces-os && sudo snap connect pieces-os:process-control :process-control && sudo snap install pieces-for-developers && pieces-os
```

Example message:
```typescript
type installPosMsg = {
  type: "installPos",
  destination: "extension"
}
```

### 'corsProxy' message type

This message is passed from the Copilot to the Extension in order for the extension to act as a proxy for requests that would be blocked by cors: i.e when you add a website as context, it must be fetched by the Copilot to be used as context

This is also the first instance of a message that is bidirectional, meaning that the Copilot is awaiting the extension's response after this message is sent.

Example message:
```typescript
type corsProxyRequestMsg = {
  type: "corsProxy",
  destination: "extension":
  data: {
    url: string,
    options?: RequestInit // this is actually a subset of RequestInit https://developer.mozilla.org/en-US/docs/Web/API/RequestInit, main importance here is to make sure to use the options['headers'] if they are present
  },
  responseId: string // this is a UUID that is used by the Copilot to pair asynchronous request / response messages
}

type corsProxyResponseMsg = {
  type: "corsProxy",
  destination: "webview",
  data: string, // this is the raw body text of the response to the HTTP request
  responseId: string // this is the same UUID that was passed in with the corsProxy request
}
```

Example bidirectional communication: 
```typescript
window.addEventListener('message', async (e) => {
  if (e.data.destination === 'webview') return;

  if (e.data.type !== 'corsProxy') return;

  // replace this fetch with something that will be able to act as a proxy for CORS
  const response = await fetch(e.data.data.url, e.data.data.options)
    .then((data) => data.text())
    .catch(() => "");

  // post the message back to the Copilot as it is awaiting a response
  window.postMessage({
    type: "corsProxy",
    destination: "webview",
    data: response,
    responseId: e.data.responseId
  })
});
```

### 'setTheme' message type

This message is passed from the Extension to the Copilot in order to set the theme of the Copilot when the user changes their theme

The theme object should be of the same type that is used in the ['theme' query parameter](#theme-query-param) outlined earlier

Example message:
```typescript
type setThemeMsg = {
  type: "setTheme",
  destination: "webview",
  data: Map // this is the theme object that is outlined earlier in the 'theme' query param section of this document
}
```

### 'addToContext' message type

This message is passed from the Extension to the Copilot in order to add some context to the current conversation

One example of this message in an existing integration is in vscode: open the file explorer, right click on a file, Pieces > Add To Copilot Context

Example message:
```typescript
type addToContextMsg = {
  type: 'addToContext',
  destination: 'webview',
  data: {
    action: 'addAnchorsToContext',
    files: Array<string>, // list of absolute file paths to add to context,
    folders: Array<string>, // list of absolute folder paths to add to context
  }
}
```

### 'copyToClipboard' message type

This message is passed from the Copilot to the Extension in order to copy some text to the Clipboard

This message is not necessary to implement if the iFrame or web browser that is rendering the Copilot has access to writing to the Clipboard

This message type is currently only required in the VS Code plugin as the iFrame that renders the Copilot does not have clipboard access

Example message:
```typescript
type copyToClipboardMsg = {
  type: "copyToClipboard",
  destination: "extension",
  data: string // the contents to copy to the clipboard
}
```

### 'loaded' message type

This message is passed from the Copilot to the Extension in order to notify that it is ready for communication

It's important to ensure that prior to sending a message to the Copilot, i.e sending an 'askCopilot' message, we first have to await the 'loaded' message. This ensures that the Copilot application has fully booted up and is ready for communication.

Example message:
```typescript
type loadedMsg = {
  type: "loaded",
  destination: "extension"
}
```

Example awaiting a loaded message prior to sending an askCopilot message
```typescript
let resolveLoading: (() => void) | null = null; // function to resolve the loadingPromise
const loadingPromise = new Promise((res) => { // promise that is resolved when the Copilot is finished loading
  resolveLoading = res;
})

window.addEventListener('message', (e) => {
  if (e.data.destination === 'webview') return;

  if (e.data.type === 'loaded') resolveLoading(); // when a 'loaded' message is received, resolve the loadingPromise
})

async function askCopilotAwaitingLoadingExample() {
  await loadingPromise; // await the loading promise prior to sending an 'askCopilot' message
  window.postMessage({
    destination: 'webview',
    type: 'askCopilot',
    query: 'hello world'
  })
}
```

### 'pasteFromClipboard' message type

This message is passed from the Copilot to the Extension in order to perform a clipboard paste

This message is not necessary to implement if the iFrame or web browser that is rendering the Copilot has access to writing to the Clipboard

This message type is currently only required in the VS Code plugin as the iFrame that renders the Copilot does not have clipboard access

This is another example of a bidirectional message, the Copilot is expecting that the extension returns the contents of the clipboard

Example message:
```typescript
type pasteFromClipboardRequestMsg = {
  type: "pasteFromClipboard",
  destination: "extension",
  responseId: string // UUID used by the Copilot to pair an asynchronous request and response message pair
}

type pasteFromClipboardResponseMsg = {
  type: "pasteFromClipboard",
  destination: "webview",
  responseId: string, // same UUID that was given in the pasteFromClipboardRequestMsg
  data: string // the current contents of the clipboard
}
```

Example bidirectional communication: 
```typescript
window.addEventListener('message', async (e) => {
  if (e.data.destination === 'webview') return;

  if (e.data.type !== 'pasteFromClipboard') return;

  const clipboard = await window.navigator.clipboard.read();

  // post the message back to the Copilot as it is awaiting a response
  window.pasteFromClipboard({
    type: "corsProxy",
    destination: "webview",
    data: clipboard,
    responseId: e.data.responseId
  })
});
```

## 6. Using an iFrame vs not using an iFrame

If possibile, you should simply set the URL of the webview to the Copilot URL that is constructed as shown earlier in this document.

In the case that you cannot do this (maybe the editor is already a browser, kind of like VS Code), then you will end up needing to use an iFrame.

There are some minor differences in how to communicate with the Copilot in this scenario.

```typescript

// If you are using an IFrame you should use
const iframe = document.querySelector('iframe');
iframe?.contentWindow?.postMessage(msg, '*'); // it's necessary to add the '*' as the 2nd parameter in the post message function as this allows any origin to post the message

// instead of 
window.postMessage(msg);
```

Also when you are creating the iFrame in the HTML, you should add some 'allow' attributes to the HTML so it can read and write to the clipboard:

```html
<iframe allow="clipboard-read; clipboard-write;" style="width: 100%; height: 100%; margin: 0px; overflow: hidden; border: none;" src="COPILOT URL HERE">
```

## 7. What to do if Pieces OS is not running

In the event that Pieces OS is not running, this means that the Copilot will not be able to be rendered. This is because Pieces OS itself is the one that locally serves the Copilot.

Because of this, it's very important to the UX to include a 'Pieces OS is not running' screen in the event that it is not.

Here is an example of one:
![Pieces OS not running example UX](pieces-os-not-running-copilot.png)