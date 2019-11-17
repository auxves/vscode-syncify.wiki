Syncify supports syncing extensions that are not in the VSCode Marketplace.

## Adding a Custom Extension

1. Get the direct download link to the VSIX file of the extension
2. Navigate to the [`vsix`][term:vsix] folder

> This folder probably won't exist if this is your first custom extension, in which case you must create it yourself.

3. Create a new file with the same name as the extension id (e.g. `arnohovhannisyan.syncify`) and make sure it has no extra file extensions like `.txt`
4. Paste the link from Step 1 into the newly created file

## Removing a Custom Extension

1. Make sure your custom extension is [disabled](#disabling-a-custom-extension)
2. Navigate to the [`vsix`][term:vsix] folder
3. Delete the file corresponding to the extension
4. Upload your changes by running `Syncify: Upload`

## Enabling a Custom Extension

1. Install its VSIX file in VSCode

> 1. Go to the `Extensions` tab
> 2. Click the three dots on the upper right corner
> 3. Click `Install from VSIX`
> 4. Select the VSIX file

2. Run `Syncify: Upload` in the command palette to upload your changes

## Disabling a Custom Extension

1. Uninstall the extension
2. Run `Syncify: Upload` in the command palette to upload your changes

[term:vsix]: https://github.com/arnohovhannisyan/vscode-syncify/wiki/Common-Terms#vsix-folder