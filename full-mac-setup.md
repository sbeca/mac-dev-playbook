# Full Mac Setup Process (for Scott Beca)

There are some things in life that just can't be automated... or aren't 100% worth the time :(

This document covers that, at least in terms of setting up a brand new Mac out of the box.

## Initial configuration of a brand new Mac

Before starting, I completed Apple's mandatory macOS setup wizard (creating a local user account, and optionally signing into my iCloud account). Once on the macOS desktop, I do the following (in order):

  - Rename the Mac machine to something following the format of `Scott's M5 MacBook Pro`, to differentiate the new machine from other machines.
    - System Settings > General > About > Name.
  - **Sign in to App Store** (since `mas` can't sign in automatically)
  - Install Apple Rosetta 2: `softwareupdate --install-rosetta --agree-to-license`
  - Give Terminal permission to manage other applications:
    - System Settings > Privacy & Security > App Management > add and enable permission for `/System/Applications/Utilities/Terminal.app`
    - This is required for Ansible to be allowed to properly install Parallels.
    - Changing this setting requires Terminal to be fully restarted, so can't be done as part of the Ansible automation, which runs within Terminal.
  - Install Ansible (following the guide in [README.md](README.md))
  - Clone mac-dev-playbook to the Mac: `mkdir ~/Documents/GitHub && cd ~/Documents/GitHub && git clone https://github.com/sbeca/mac-dev-playbook.git`
  - Install required Ansible roles for the playbook: `cd ~/Documents/GitHub/mac-dev-playbook && ansible-galaxy install -r requirements.yml`
  - Run the playbook: `ansible-playbook main.yml --ask-become-pass`
  - There are currently a few issues that could lead to the playbook hitting an error and failing. If that happens check:
    - If the errors were during Homebrew package installation and you're running macOS 26.5+, then that might be an issue with the old Ansible version originally installed. Try:
      - Close and then reopen a new Terminal window, to attempt to use the new Ansible version installed via the previous Ansible run.
      - Re-run: `export PATH="/opt/homebrew/bin:$PATH:$HOME/Library/Python/3.9/bin"`
      - Re-run the playbook: `ansible-playbook main.yml --ask-become-pass`
    - If the errors were during the installation of dockutil, try:
      - Agree to the Xcode license: `sudo xcodebuild -license agree`
      - Re-run the playbook: `ansible-playbook main.yml --ask-become-pass`
    - If `configure_local_llm` is `true` then errors might occur when trying to download models. So try:
      - Close the Terminal window.
      - Open the LM Studio app once, and let it do the initial setup, selecting these options:
        - Skip downloading any models.
        - Turn on Developer Mode.
        - Disable starting of local LLM service on login.
      - Close the LM Studio app.
      - Open a new Terminal window.
      - Re-run the playbook: `ansible-playbook main.yml --ask-become-pass`
  - Once the playbook has successfully run without any errors, restart computer.
  - Install or complete setup for old-fashioned apps:
    - Open Google Chrome, accept it as the default web browser, and sign into my Google account.
    - Open Stats app, and change setting to start at login.
    - Sign in to Affinity app.
    - Enter license into Sublime Merge.
    - Enter license into Parallels.
    - Open and log into the following apps as required: Discord, Slack, Steam, Signal.
  - Manual settings to automate someday:
    - System Preferences:
      - Privacy & Security > Full Disk Access > enable "Terminal"

## When formatting old Mac

  - **TODO:** Check whether I need to reclaim license for Sublime Merge.
  - **TODO:** Check whether I need to reclaim license for Parallels.
  - Make sure any changes to `~/Library/Application Support/Code/User/settings.json` have been committed to this repo at path `files/vscode/settings.json`.
  - Make sure any changes to `~/Library/Preferences/eu.exelban.Stats.plist` have been committed to this repo at path `files/preferences/eu.exelban.Stats.plist`.
  - Make sure that any other changes to this repo, or the associated `dotfiles` repo, have been committed and pushed.
  - Follow Apple's guide [here](https://support.apple.com/en-au/HT212749)
