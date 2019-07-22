## Using HTTPS (recommended)

1. Open the Command Palette (`Ctrl`+`Shift`+`P`) and run `Syncify: Upload`.
2. Click `Login with GitHub`.
3. Authorize `Syncify` to access your GitHub repositories.

If this is your first time using this extension:

4. Choose the name of your new settings repository by entering it in the first text box.
5. Click `Create` to create it and click `Close` to return to VSCode.

If you have already uploaded our settings before:

4. Enter the name of your existing settings repository in the second text box.
5. Click `Use This` to register it and click `Close` to return to VSCode.

Finally, open the Command Palette (`Ctrl`+`Shift`+`P`) and run `Syncify: Upload` if you just created a repository, or `Syncify: Download` if you've already uploaded your settings before.

## Using SSH

SSH can be used to authenticate more securely with your remote repository.

> Please note that you must have SSH set up to use this method.

1. Open the Command Palette (`Ctrl`+`Shift`+`P`) and run `Syncify: Upload`.
2. Click `Edit Configuration`.
3. Scroll to the bottom and enter your git repository's SSH URL (e.g. `ssh@github.com:username/repository`) into the `Repo URL` field.

Finally, open the Command Palette (`Ctrl`+`Shift`+`P`) and run `Syncify: Upload` if you just created a repository, or `Syncify: Download` if you've already uploaded your settings before.