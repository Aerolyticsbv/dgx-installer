# Install DGX

This program sets up Claude Code and Claude Desktop to use the model on the Aerolytics DGX. Download the file for your computer and open it.

[Nederlandse versie](README.md)

## macOS

[Download for Mac](https://github.com/Aerolyticsbv/dgx-installer/releases/latest/download/dgx-installeren-mac.zip)

1. Open the zip and double-click `dgx-installeren.command`.
2. Does your Mac say the file can't be opened? Open System Settings, then Privacy & Security, and click "Open Anyway".

## Windows

[Download for Windows](https://github.com/Aerolyticsbv/dgx-installer/releases/latest/download/dgx-installeren-windows.cmd)

1. Does Edge say the file "isn't commonly downloaded"? Choose "Keep".
2. Open the file. Does Windows say "Windows protected your PC"? Click "More info", then "Run anyway".

## Linux

[Download for Linux](https://github.com/Aerolyticsbv/dgx-installer/releases/latest/download/dgx-installeren-linux.sh)

1. Right-click the file and choose Properties.
2. Turn on "Allow executing file as program".
3. Double-click the file and choose "Run".

## Set up the Claude app

The program puts the file `.dgx/dgx-claude-desktop.json` in your home folder. You use it once to set up the Claude app.

1. Click Help, Troubleshooting, Enable Developer Mode. The app restarts.
2. Click Developer, Configure Third-Party Inference...
3. Click "Default" at the top right, choose Import configuration... and pick the file above.
4. Click Apply Changes. The app restarts and now uses our model.
5. Do you see "Welcome to Claude"? Choose "Sign in with your organization", never "Sign in with Claude.ai".

## Claude on your phone (Happy)

Happy lets you follow and steer a Claude session that runs on your computer from your phone. The program installs Happy on your computer. On your phone you need the Happy app, for iPhone or Android (https://happy.engineering).

1. In the terminal, type `dgx-happy` instead of `dgx`.
2. The first time, Happy asks how you want to sign in. Choose "Mobile App" and scan the QR code with the Happy app.
3. The session now shows up in the app. What you type there, Claude runs on your computer, so the computer has to stay on.

Happy can't take over a session you started with `dgx` while it runs. Stop it with Ctrl+C twice and type `dgx-happy --continue` in the same folder. The conversation picks up where it was, on your phone too. For an older conversation, use the code Claude shows when it stops: `dgx-happy --resume <code>`.

## VS Code

You don't need VS Code. To use it on Windows, install it with the "User Installer" from https://code.visualstudio.com/download, then run the program again.

## Updates and help

Run the program again to update. Your regular `claude` keeps working with your own Anthropic account. If something doesn't work, ask Stijn.
