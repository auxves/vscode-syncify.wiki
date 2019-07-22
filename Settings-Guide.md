## Configuring Syncify

To configure Syncify, run `Syncify: Open Settings` in the command palette. This will open a page where you can change most settings using a pretty interface. To open the raw settings file, click on the pencil on the bottom right corner.

## Default Settings

```json
{
  "method": "repo",
  "repo": {
    "url": "",
    "profiles": [
      {
        "branch": "master",
        "name": "main"
      }
    ],
    "currentProfile": "main"
  },
  "file": {
    "path": ""
  },
  "github": {
    "token": "",
    "endpoint": "https://github.com",
    "user": ""
  },
  "ignoredItems": [
    "**/workspaceStorage",
    "**/globalStorage/state.vscdb*",
    "**/globalStorage/arnohovhannisyan.syncify",
    "**/.git"
  ],
  "autoUploadDelay": 20,
  "watchSettings": false,
  "removeExtensions": true,
  "syncOnStartup": false,
  "hostname": "",
  "forceDownload": false,
  "forceUpload": false
}
```

## Method

Type: `"repo" | "file"`

This is the method that is used by Syncify to sync your settings.

```ts
{
  "method": "repo" // Available options: "repo", "file"
}
```

## Repo

These are settings specific to the `Repo` method.

```ts
{
  "repo": {
    "url": "https://username:token@github.com/username/repository",
    "profiles": [
      {
        "branch": "master",
        "name": "main"
      }
    ],
    "currentProfile": "main"
  }
}
```

### URL

Type: `string`

This is the URL to your `Git` repository.

```ts
{
  "repo": {
    "url": "https://username:token@github.com/username/repository"
  }
}
```

### Profiles

Type: `IProfile[]`

This is the list of profiles used to sync multiple settings.

```ts
{
  "repo": {
    "profiles": [
      {
        "branch": "master",
        "name": "main"
      }
    ]
  }
}
```

### Current Profile

Type: `string`

This is the profile currently being used by Syncify.

```ts
{
  "repo": {
    "currentProfile": "main"
  }
}
```

## File

These are settings specific to the `File` method. 

```ts
{
  "file": {
    "path": "~/Dropbox/syncify"
  }
}
```

### Path

Type: `string`

This is the folder that your settings are exported to when using the `File` method.

```ts
{
  "file": {
    "path": "~/Dropbox/syncify"
  }
}
```

## GitHub

These are settings specific to the login process.

```ts
{
  "github": {
    "token": "1a2b3c4d5e...",
    "endpoint": "https://github.com",
    "user": "octocat"
  }
}
```

### Token

Type: `string`

This is the token retrieved from GitHub during the login process.

```ts
{
  "github": {
    "token": "1a2b3c4d5e..."
  }
}
```

### Endpoint

Type: `string`

This is the endpoint used during the login process. It can be replaced with a GitHub enterprise URL to use that specific instance.

```ts
{
  "github": {
    "endpoint": "https://github.com"
  }
}
```

### User

Type: `string`

This is the username fetched during the login process.

```ts
{
  "github": {
    "user": "octocat"
  }
}
```

## Ignored Items

Type: `string[]`

These are [globs](https://en.wikipedia.org/wiki/Glob_%28programming%29) used to exclude certain files/folders from being uploaded.

```ts
{
  "ignoredItems": [
    "**/workspaceStorage",
    "**/globalStorage/state.vscdb*",
    "**/globalStorage/arnohovhannisyan.syncify",
    "**/.git"
  ]
}
```

## Auto Upload Delay

Type: `number`

This is the amount of time (in seconds) the extension waits before auto-uploading your settings. It is only used if [`watchSettings`](#watch-settings) is turned on.

```ts
{
  "autoUploadDelay": 20
}
```

## Watch Settings

Type: `boolean`

This determines whether the extension automatically uploads your settings when you change them.

```ts
{
  "watchSettings": false
}
```

## Remove Extensions

Type: `boolean`

This determines whether extensions removed on other machines should be removed when downloading.

```ts
{
  "removeExtensions": true
}
```

## Sync On Startup

Type: `boolean`

This determines whether `Syncify: Sync` should be run on VSCode startup.

```ts
{
  "syncOnStartup": true
}
```

## Hostname

Type: `string`

This is the value used by the `host` attribute for Sync Pragmas

```ts
{
  "hostname": "laptop"
}
```

## Force Download

Type: `boolean`

This determines whether settings should be downloaded even if they are already up to date.

```ts
{
  "forceDownload": false
}
```

## Force Upload

Type: `boolean`

This determines whether settings should be uploaded even if they are already up to date or newer.

```ts
{
  "forceUpload": false
}
```