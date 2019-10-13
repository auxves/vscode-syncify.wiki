Syncify supports using profiles to have different settings for different occasions.

> Note: Profiles are currently only supported using the default `Git` method

## Creating a New Profile

To create a new profile:

1. Run `Syncify: Open Settings` in the command palette
2. Click `Open file in editor`
3. Add a new object to the `repo -> profiles` array with the following format

```json
{
  "branch": "<BRANCH>",
  "name": "<NAME>"
}
```

`<BRANCH>` is the Git branch that will be used to store your settings, while `<NAME>` is the name of the profile.

## Switching the Current Profile

1. Run `Syncify: Switch profile` in the command palette
2. Select the profile you want to switch to

## Example Configuration

```json
{
  "syncer": "repo",
  "repo": {
    "url": "...",
    "profiles": [
      {
        "branch": "master",
        "name": "main"
      },
      {
        "branch": "react",
        "name": "react-tools"
      }
    ],
    "currentProfile": "react-tools"
  }
}
```