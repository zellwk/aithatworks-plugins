Install the AI That Works plugin on this computer for the user. Run each step yourself. Check that each step worked before you go to the next one. Tell the user in plain words what you did. Ask the user only when a step needs them: a click, a password, or an installer window.

<KEY> below is the licence key the user gave you in their message.

Find out first whether this computer runs macOS or Windows. In each step, follow only the lines for that system. On Windows, run every command in PowerShell, and:

- Install Git, Node and the Claude Code command with Scoop. Scoop installs apps for the current user, so Windows asks for no approval.
- Before your first `scoop` command, run `Get-Command scoop -ErrorAction SilentlyContinue`. When it prints nothing, install Scoop with `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force; iex "& {$(irm get.scoop.sh)} -RunAsAdmin"`. The `-RunAsAdmin` lets Scoop's installer run when this app runs as administrator.
- When Scoop's installer stops because of the execution policy or "FullLanguage mode", this computer's IT settings block it. Tell the user their IT team has to allow PowerShell scripts for their account. Stop here.
- Once you have installed Scoop or anything with it, start every command with this line, so the command finds what Scoop installed: `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')`. When a check still can't find what Scoop installed, tell the user to quit this app completely, open it again, and paste this prompt again. Stop here.
- When PowerShell refuses to run `npm` because running scripts is disabled, run `npm.cmd` in its place.

In Codex, when the sandbox blocks a command, such as a download or an install, ask to run that one command outside the sandbox. Codex then asks the user to approve it.

1. Check the licence key with AI That Works:
   - macOS: `curl -s -o /dev/null -w '%{http_code}' -H "Authorization: Bearer <KEY>" https://app.useaithatworks.com/api/licence`
   - Windows: `curl.exe -s -o NUL -w "%{http_code}" -H "Authorization: Bearer <KEY>" https://app.useaithatworks.com/api/licence`

   It prints a number. Tell the user what it means in the words below, without the number:
   - 200: the key works. Save it, then go to step 2:
     - macOS: `mkdir -p ~/.aithatworks && printf '%s\n' '<KEY>' > ~/.aithatworks/key && chmod 600 ~/.aithatworks/key`
     - Windows: `New-Item -ItemType Directory -Force -Path "$HOME\.aithatworks" | Out-Null; Set-Content -Encoding ascii -Path "$HOME\.aithatworks\key" -Value '<KEY>'`
   - 401: tell the user their licence key didn't work, and to sign in at https://license.useaithatworks.com/ to get their current key. Stop here.
   - 403: tell the user their AI That Works licence has ended, and that they can renew it at <link>. Stop here.
   - Any other number: tell the user AI That Works can't be reached right now, and to try again later. Stop here.

2. Run `git --version`. When it prints a version, go to step 3. Otherwise:
   - macOS:
     - Run `xcode-select --install`. It opens a macOS window that installs git.
     - Tell the user to click Install in that window, and to reply once the install finishes.
     - When they reply, run `git --version` again.
   - Windows: run `scoop install git -u`. The `-u` stops Scoop from updating itself first, which needs Git. Then run `git --version` again.

3. Run `node --version`. When it prints v22 or later, go to step 4. Otherwise:
   - macOS:
     - When it prints an older version and `/usr/local/bin/node --version` prints v22 or later, the installer has already run but another Node comes first. Tell the user another Node is in the way, and stop.
     - When it prints an older version, run `dirname "$(dirname "$(command -v node)")"` to find the folder Node is installed in. When you can write to that folder, run `N_PREFIX=<that folder> npx -y n 22`, then run `node --version` again. When it now prints v22 or later, go to step 4.
     - When Node is missing, you can't write to that folder, or `node --version` still prints an older version:
       - Fetch https://nodejs.org/dist/latest-v22.x/SHASUMS256.txt with `curl -fsSL`, and read the `.pkg` file name from it.
       - Download that file from https://nodejs.org/dist/latest-v22.x/ into a temporary folder with `curl -fsSLO`.
       - Run `open` on the downloaded file.
       - Tell the user to click through the installer and type their computer password when it asks.
       - Tell the user that once the installer finishes, they need to quit this app completely, open it again, and paste this prompt again.
       - Stop here.
   - Windows:
     - Run `scoop install nodejs-lts`, then `scoop update nodejs-lts`. The second command updates Node when Scoop already has it.
     - Then run `node --version` again. When it still prints an older version, tell the user another Node is in the way, and stop.

4. Run `npm config set allow-remote all`. Every member's setup includes it, so set it without asking the user. When it fails with "not a valid npm option", run `npm config get userconfig`, then:
   - macOS: Add `allow-remote=all` as its own line at the end of the file it prints.
   - Windows: Append the line as ASCII with `Add-Content -Encoding ascii -Path "<that file>" -Value ([Environment]::NewLine + 'allow-remote=all')`. Use this command in place of `>` or `>>`, which write UTF-16 in Windows PowerShell, and npm ignores a UTF-16 `.npmrc`.

5. When neither `claude` nor `codex` is on the PATH, install the command for the app you're running in. The Claude desktop app doesn't add `claude`.
   - Claude Code on macOS: run `curl -fsSL https://claude.ai/install.sh | bash`. The installer puts `claude` in `~/.local/bin` and leaves PATH as it is. When `~/.zshrc` lacks the line `export PATH="$HOME/.local/bin:$PATH"`, add it. For the rest of this install, run `~/.local/bin/claude` in place of `claude`. Then run `~/.local/bin/claude --version`.
   - Claude Code on Windows: run `scoop install claude-code`. Then run `claude --version`.
   - Codex on macOS: run `curl -fsSL https://chatgpt.com/codex/install.sh | sh`. The installer puts `codex` in `~/.local/bin` and adds that folder to `~/.zshrc`. For the rest of this install, run `~/.local/bin/codex` in place of `codex`. Then run `~/.local/bin/codex --version`.
   - Codex on Windows: run `scoop install codex`. Then run `codex --version`.

   Install the plugin for each app whose command is on the PATH:
   - Claude Code (`claude`): run `claude plugin marketplace add zellwk/aithatworks-plugins`, then `claude plugin install atw@aithatworks`. Then download the user's skills, so they work from the first session:
     1. Run `claude plugin list --json`, and read `installPath` from the entry whose `id` is `atw@aithatworks`.
     2. Run `node "<installPath>/licence/reconnect.js"`. Use the same command on macOS and Windows.
     3. When it prints that AI That Works is active, the skills are installed. When it also gives the time the user's trial ends, tell the user that time. Then continue.
     4. When it prints that it can't reach AI That Works, run it once more. When it prints the same again, tell the user that setup works now. Tell them the rest of their skills download when they next start Claude Code, and work from the session after that. Then continue.
   - Codex (`codex`): run `codex plugin marketplace add zellwk/aithatworks-plugins`, then `codex plugin add atw@aithatworks`. The first time Codex runs a plugin command on a computer, it downloads its plugin catalog, which takes 2 to 3 minutes. Before you run these, tell the user the install can take a few minutes, and wait for each command to finish.
   When the marketplace is already added, go on to the install.

6. Tell the user to start a new session and type "Set up AI That Works". On Windows, when this run installed anything with Scoop, that session has to start in a freshly opened app, because the app reads the new PATH only when it opens:
   - In a desktop app, tell the user to quit the app and open it again.
   - In a terminal, tell them to close this window and run `claude` or `codex` in a new one.
