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

export function evaluateCalcInColorString(colorString: string): string {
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

function cssColorToArgb(color: string) {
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

export default function getTheme() {
	const style = getComputedStyle(document.body);
	const darkMode = document.body.classList.contains('theme-dark');
	try {
		const theme = {
			darkMode,
			error: cssColorToArgb(style.getPropertyValue('--text-error')),
			onPrimary: cssColorToArgb(style.getPropertyValue('--text-normal')),
			onSecondary: cssColorToArgb(style.getPropertyValue('--text-normal')),
			onSurface: cssColorToArgb(style.getPropertyValue('--text-normal')),
			primary: cssColorToArgb(style.getPropertyValue('--text-normal')),
			primaryContainer: cssColorToArgb(
				style.getPropertyValue('--background-modifier-border-hover')
			),
			scaffoldBackgroundColor: cssColorToArgb(
				style.getPropertyValue('--background-secondary')
			),
			secondary: cssColorToArgb(
				style.getPropertyValue('--background-modifier-border')
			),
			surface: cssColorToArgb(style.getPropertyValue('--interactive-normal')),
		};

		return theme;
	} catch (e) {
		console.log(e);
		return {
			darkMode,
		};
	}
}
```
</details>