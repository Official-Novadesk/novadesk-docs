---
title: app
description: App lifecycle, logging, version, and path management.
---

# app

Control the Novadesk runtime, manage [settings](/guides/settings-file) and [logging](/api/logging) preferences, query paths, and persist widget state across sessions.

```javascript
import { app } from 'novadesk';
```

::: info Availability
Available in the [Main script](/guides/script-types.html#main-script-the-brain) only.
:::

#### Table of Contents
[[toc]]

## Lifecycle

<MethodBox
  name="app.reload()"
  badge="app"
  badgeType="core"
>

Reloads all active widget scripts. Equivalent to `app.refresh()`.

<template #example>

```javascript
app.reload();
```

</template>
</MethodBox>

<MethodBox
  name="app.refresh()"
  badge="app"
  badgeType="core"
>

Alias of `app.reload()`. Reloads all active widget scripts.

<template #example>

```javascript
app.refresh();
```

</template>
</MethodBox>

<MethodBox
  name="app.exit()"
  badge="app"
  badgeType="core"
>

Exits the Novadesk application gracefully.

<template #example>

```javascript
app.exit();
```

</template>
</MethodBox>

<MethodBox
  name="app.clearImageCache()"
  badge="app"
  badgeType="core"
  returns="boolean"
>
<template #returns><code>true</code> if the cache files were deleted, <code>false</code> during shutdown.</template>

Deletes all cached online images from the `cache\image-cache` folder in the AppData directory. Images already displayed keep rendering; the next widget load re-downloads and re-caches them.

<template #example>

```javascript
if (app.clearImageCache()) {
  console.log("Image cache cleared");
}
```

</template>
</MethodBox>

<MethodBox
  name="app.clearFontCache()"
  badge="app"
  badgeType="core"
  returns="boolean"
>
<template #returns><code>true</code> if the cache files were deleted, <code>false</code> during shutdown.</template>

Deletes all cached online fonts from the `cache\font-cache` folder in the AppData directory. Fonts already displayed keep rendering; the next widget load re-downloads and re-caches them.

<template #example>

```javascript
if (app.clearFontCache()) {
  console.log("Font cache cleared");
}
```

</template>
</MethodBox>

<MethodBox
  name="app.beginWindowBatch()"
  badge="app"
  badgeType="core"
>

Begins a window visibility batch. All subsequent `show()` and `hide()` calls on widget windows are deferred until `app.endWindowBatch()` is called. Use this to prevent visual flicker when toggling multiple windows at once.

::: tip
Always pair `beginWindowBatch()` with `endWindowBatch()`. Forgetting to call `endWindowBatch()` will leave all windows frozen in their current visibility state.
:::

<template #example>

```javascript
app.beginWindowBatch();
win1.show();
win2.hide();
win3.show();
app.endWindowBatch(); // all changes applied atomically
```

</template>
</MethodBox>

<MethodBox
  name="app.endWindowBatch()"
  badge="app"
  badgeType="core"
>

Ends a window visibility batch started by `app.beginWindowBatch()` and flushes all deferred show/hide operations.

<template #example>

```javascript
app.beginWindowBatch();
win1.show();
win2.hide();
app.endWindowBatch();
```

</template>
</MethodBox>

<MethodBox
  name="app.requestSingleInstanceLock()"
  badge="app"
  badgeType="core"
  returns="boolean"
>
<template #returns><code>true</code> if the single-instance lock was acquired, <code>false</code> if another instance already holds it.</template>

Attempts to acquire the global single-instance mutex. Returns `true` on success. If another Novadesk instance already holds the lock, returns `false`. Use this when building standalone launcher widgets that should only run once.

<template #example>

```javascript
const hasLock = app.requestSingleInstanceLock();
if (!hasLock) {
  console.log("Another instance is already running");
  app.exit();
}
```

</template>
</MethodBox>

<MethodBox
  name="app.releaseSingleInstanceLock()"
  badge="app"
  badgeType="core"
  returns="boolean"
>
<template #returns>Always returns <code>true</code>.</template>

Releases the single-instance lock acquired by `app.requestSingleInstanceLock()`.

<template #example>

```javascript
app.releaseSingleInstanceLock();
```

</template>
</MethodBox>

<MethodBox
  name="app.isFirstRun()"
  badge="app"
  badgeType="core"
  returns="boolean"
>
<template #returns><code>true</code> on the first launch when no settings file exists, <code>false</code> on subsequent launches.</template>

Returns whether this is the first time Novadesk has been launched. Useful for showing onboarding UI or setting initial defaults.

<template #example>

```javascript
if (app.isFirstRun()) {
  console.log("Welcome! Running for the first time.");
  app.storage.set("ui.theme", "dark");
}
```

</template>
</MethodBox>

## Settings and Logging

For a full explanation of how these settings interact, see the [Logging](/api/logging.html) page.

<MethodBox
  name="app.enableDebugging(enable)"
  badge="app"
  badgeType="core"
  :parameters="[
    { name: 'enable', type: 'boolean', description: 'true to enable debug-level logging so console.debug() output becomes visible. false reverts to standard Info-level logging.' }
  ]"
>

Sets the global log level. When `true`, `console.debug()` output becomes visible in the log and console. Persisted to `settings.json`.

<template #example>

```javascript
app.enableDebugging(true);
console.debug("Diagnostic info now visible");
```

</template>
</MethodBox>

<MethodBox
  name="app.disableLogging(disable)"
  badge="app"
  badgeType="core"
  :parameters="[
    { name: 'disable', type: 'boolean', description: 'true to silence all log output (console and file). false resumes logging.' }
  ]"
>

Completely suppresses all logging output when `true`. Both console and file output are stopped. Persisted to `settings.json`.

<template #example>

```javascript
app.disableLogging(true);  // silence everything in production
```

</template>
</MethodBox>

<MethodBox
  name="app.saveLogToFile(enable)"
  badge="app"
  badgeType="core"
  :parameters="[
    { name: 'enable', type: 'boolean', description: 'true to append log output to logs.log in the AppData directory. false stops file logging.' }
  ]"
>

Enables or disables persistent log file output. When `true`, logs are appended to `logs.log` in the AppData directory. Persisted to `settings.json`.

<template #example>

```javascript
app.saveLogToFile(true);
console.log("Log path:", app.getLogPath());
```

</template>
</MethodBox>

<MethodBox
  name="app.useHardwareAcceleration(enable)"
  badge="app"
  badgeType="core"
  :parameters="[
    { name: 'enable', type: 'boolean', description: 'true to use Direct2D hardware rendering (default). false uses software rendering.' }
  ]"
>

Enables or disables Direct2D hardware acceleration. Persisted to `settings.json`.

::: warning Requires restart
This setting is saved immediately but only takes effect after restarting Novadesk.
:::

<template #example>

```javascript
app.useHardwareAcceleration(false); // switch to software rendering
```

</template>
</MethodBox>

## Paths and Version

<MethodBox
  name="app.getAppDataPath()"
  badge="app"
  badgeType="core"
  returns="string"
>
<template #returns>Absolute path to the Novadesk AppData directory, ending with a path separator.</template>

Returns the path to the Novadesk AppData folder used for settings, logs, and storage. In portable mode this is the executable directory. Otherwise it is `%APPDATA%\Novadesk\`.

<template #example>

```javascript
console.log(app.getAppDataPath());
// "C:/Users/Me/AppData/Roaming/Novadesk/"
```

</template>
</MethodBox>

<MethodBox
  name="app.getSettingsFilePath()"
  badge="app"
  badgeType="core"
  returns="string"
>
<template #returns>Absolute path to the active <code>settings.json</code> file.</template>

Returns the full path to the Novadesk settings file.

<template #example>

```javascript
console.log(app.getSettingsFilePath());
```

</template>
</MethodBox>

<MethodBox
  name="app.getLogPath()"
  badge="app"
  badgeType="core"
  returns="string"
>
<template #returns>Absolute path to <code>logs.log</code> if file logging is enabled, or an empty string if it is not.</template>

Returns the path to the current log file. Only non-empty when `app.saveLogToFile(true)` has been called or the `saveLogToFile` setting is enabled.

<template #example>

```javascript
const logPath = app.getLogPath();
if (logPath) {
  console.log("Logging to:", logPath);
}
```

</template>
</MethodBox>

<MethodBox
  name="app.isPortable()"
  badge="app"
  badgeType="core"
  returns="boolean"
>
<template #returns><code>true</code> when running in portable mode, <code>false</code> otherwise.</template>

Returns whether Novadesk is running in portable mode. Portable mode is detected at runtime based on whether the executable directory is writable and is not a system directory.

<template #example>

```javascript
if (app.isPortable()) {
  console.log("Portable mode — data stored next to the exe");
}
```

</template>
</MethodBox>

<MethodBox
  name="app.getProductVersion()"
  badge="app"
  badgeType="core"
  returns="string"
>
<template #returns>The product version string from the executable's version resources.</template>

Returns the product version. For widgets packaged with `nwm`, this reports the version from `meta.json`.

<template #example>

```javascript
console.log("Version:", app.getProductVersion()); // e.g. "1.2.0.0"
```

</template>
</MethodBox>

<MethodBox
  name="app.getFileVersion()"
  badge="app"
  badgeType="core"
  returns="string"
>
<template #returns>The file version string from the executable's version resources.</template>

Returns the file version from the executable. For `nwm`-packaged widgets, this reports the value from `meta.json`.

<template #example>

```javascript
console.log("File version:", app.getFileVersion());
```

</template>
</MethodBox>

<MethodBox
  name="app.getNovadeskVersion()"
  badge="app"
  badgeType="core"
  returns="string"
>
<template #returns>The hardcoded Novadesk engine version string.</template>

Returns the Novadesk engine version. This is always the engine version, even inside `nwm`-packaged widgets where `getProductVersion()` would return the widget's own version.

<template #example>

```javascript
console.log("Engine:", app.getNovadeskVersion()); // e.g. "0.9.9.0"
```

</template>
</MethodBox>

## Command-Line Arguments

`app.argv` and `app.rawArgv` are static array properties set at startup. They are not functions — read them directly as arrays.

<MethodBox
  name="app.argv"
  badge="app"
  badgeType="core"
>

An array of **filtered** command-line arguments. Internal Novadesk flags (e.g. `--single-instance`, `--portable`) are stripped. The array contains: the executable path, the entry script path, and any user-supplied arguments.

This is the recommended array to read when your widget accepts custom arguments.

<template #example>

```javascript
// Launch: novadesk.exe index.js --theme dark --port 3000
console.log(app.argv);
// ["C:/path/to/novadesk.exe", "index.js", "--theme", "dark", "--port", "3000"]

const args = app.argv.slice(2); // user args only
```

</template>
</MethodBox>

<MethodBox
  name="app.rawArgv"
  badge="app"
  badgeType="core"
>

An array of **all** raw command-line arguments exactly as passed to the process, including internal Novadesk flags. Use `app.argv` for user-facing argument parsing.

<template #example>

```javascript
console.log(app.rawArgv);
// ["C:/path/to/novadesk.exe", "index.js", "--single-instance", "--theme", "dark"]
```

</template>
</MethodBox>

## Storage


`app.storage` is a simple persistent key/value store. Values are JSON-serialized and saved to `storage.json` in the AppData directory. Keys are strings; values can be any JSON-serializable type.

::: info Read-modify-write on every call
Each `set` and `remove` call reads the full `storage.json` file, applies the change in memory, and writes the entire file back. For high-frequency updates, batch changes or use the `fs` module to manage your own storage file.
:::

<MethodBox
  name="app.storage.get(key [, defaultValue])"
  badge="storage"
  badgeType="core"
  returns="any"
  :parameters="[
    { name: 'key', type: 'string', description: 'Storage key to read. Throws TypeError if not a string.' },
    { name: 'defaultValue', type: 'any', optional: true, description: 'Returned when the key does not exist. Defaults to undefined.' }
  ]"
>
<template #returns>The stored value if the key exists, otherwise <code>defaultValue</code> or <code>undefined</code>.</template>

Reads a value from persistent storage. Loads the storage file fresh on every call.

<template #example>

```javascript
const theme = app.storage.get("ui.theme", "dark");
const count = app.storage.get("session.count", 0);
const profile = app.storage.get("profile"); // undefined if not set
```

</template>
</MethodBox>

<MethodBox
  name="app.storage.set(key, value)"
  badge="storage"
  badgeType="core"
  returns="boolean"
  :parameters="[
    { name: 'key', type: 'string', description: 'Storage key to write. Throws TypeError if not a string.' },
    { name: 'value', type: 'any', description: 'JSON-serializable value to store. Overwrites any existing value at this key.' }
  ]"
>
<template #returns><code>true</code> if the value was saved successfully, <code>false</code> if the file could not be written.</template>

Writes a value to persistent storage. Creates the storage file if it does not exist.

<template #example>

```javascript
app.storage.set("ui.theme", "dark");
app.storage.set("profile", { name: "Alice", pro: true });
app.storage.set("session.count", 42);
```

</template>
</MethodBox>

<MethodBox
  name="app.storage.remove(key)"
  badge="storage"
  badgeType="core"
  returns="boolean"
  :parameters="[
    { name: 'key', type: 'string', description: 'Storage key to delete. Throws TypeError if not a string.' }
  ]"
>
<template #returns><code>true</code> if the key existed and was removed and the file was saved successfully. <code>false</code> if the key was not found or the file could not be written.</template>

Deletes a key from persistent storage.

<template #example>

```javascript
const removed = app.storage.remove("session.count");
if (!removed) {
  console.log("Key did not exist");
}
```

</template>
</MethodBox>

## Windows Theme

<MethodBox
  name="app.setWindowsTheme(theme)"
  badge="app"
  badgeType="core"
  returns="boolean"
  :parameters="[
    { name: 'theme', type: 'string', description: 'Theme mode: system, dark, or light.' }
  ]"
>
<template #returns><code>true</code> when applied. Throws <code>TypeError</code> if the value is not one of the supported strings.</template>

Sets the theme mode used by Novadesk's native windows, menus, and settings panels, saves it to `common_settings.json`, and notifies active windows to refresh their appearance.

<template #example>

```javascript
app.setWindowsTheme("dark");
```

</template>
</MethodBox>

<MethodBox
  name="app.getWindowsTheme()"
  badge="app"
  badgeType="core"
  returns="string"
>
<template #returns>The configured theme preference: <code>"system"</code>, <code>"dark"</code>, or <code>"light"</code>.</template>

Returns the saved Windows theme preference from `common_settings.json`.

<template #example>

```javascript
console.log("Theme mode:", app.getWindowsTheme());
```

</template>
</MethodBox>

<MethodBox
  name="app.isDarkMode()"
  badge="app"
  badgeType="core"
  returns="boolean"
>
<template #returns><code>true</code> if Novadesk is currently rendering in dark mode, otherwise <code>false</code>.</template>

Checks whether dark mode is currently active (taking both the saved preference and the Windows OS theme into account when set to `"system"`).

<template #example>

```javascript
if (app.isDarkMode()) {
  console.log("Dark mode is active");
}
```

</template>
</MethodBox>
