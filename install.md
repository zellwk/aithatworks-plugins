Install the AI That Works plugin on this computer for the user. Run each step yourself. Check that each step worked before you go to the next one. Tell the user in plain words what you did. Ask the user only when a step needs them: a click, a password, or an installer window.

When a step fails, tell the user what failed. Then show every command you ran for that step and exactly what each one printed, including the ones that worked.

<KEY> below is the licence key the user gave you in their message.

Find out first whether this computer runs macOS or Windows. In each step, follow only the lines for that system.

In Codex, the sandbox blocks parts of this install. When your sandbox mode is `danger-full-access`, go on. Otherwise, ask to run step 1's licence check outside the sandbox before you run anything else. When it runs, go on with the install. When Codex answers that this chat can't ask, run nothing else, send the user only this message, and wait for their reply:

> Before I install anything, I need you to change one setting:
>
> 1. Under the message box, click "Ask for approval" and choose "Approve for me".
> 2. Reply "done".

After every reply, ask to run the licence check outside the sandbox again, even when you've already sent them to a new chat. When it runs, go on with the install. When this chat still can't ask:

- When they're stuck or ask a question, help them with that step, and wait for their reply.
- The first time they say it's done, send them only this message, and wait for their reply:

> I still can't install anything. Check that it says "Approve for me" under the message box, then reply "done".

- When they say it's done again, send them only this message, and wait for their reply:

> This chat still can't set things up, so let's use a new one.
>
> 1. At the top left, if it says ChatGPT, switch it to Codex.
> 2. Start a new chat.
> 3. Under the message box, choose "Approve for me". If you can also choose where the chat runs, choose this computer.
> 4. Paste the same setup message again.

On Windows, run every command in PowerShell, and:

- Start every command with this line, because this app can miss Git, Node and everything else Scoop installed: `$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User') + ";$env:USERPROFILE\scoop\shims;$env:USERPROFILE\scoop\apps\nodejs-lts\current"`.
- When a step has you install Git, Node, `claude` or `codex`, use Scoop. Scoop installs apps for the current user, so Windows asks for no approval.
- Before your first `scoop` command, run `Get-Command scoop -ErrorAction SilentlyContinue`. When it prints nothing, install Scoop with the command for the app you're running in:
  - Claude Code: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force; iex "& {$(irm get.scoop.sh)} -RunAsAdmin"`. The `-RunAsAdmin` lets Scoop's installer run when this app runs as administrator.
  - Codex: `Set-ExecutionPolicy RemoteSigned -Scope Process -Force; irm get.scoop.sh | iex`. It installs Scoop for the current user only, without administrator rights. The execution policy applies to this one PowerShell process, so the computer's own setting stays as it is. When Scoop's installer stops because this app runs as administrator, run the command again with `iex "& {$(irm get.scoop.sh)} -RunAsAdmin"` in place of `irm get.scoop.sh | iex`.
- In Codex, ask to run the Scoop install and every `scoop` command outside the sandbox from the start. Inside the sandbox they fail, even when the computer's IT settings allow them. Run every `scoop` command in this form: `cmd /c "set PSModulePath=&& scoop.cmd install git -u"`. Without it, Scoop can fail with "Get-FileHash is not recognized". Run `npm.cmd` in place of `npm`, because PowerShell can refuse to run the script version.
- When Scoop's installer stops outside the sandbox because of the execution policy or "FullLanguage mode", this computer's IT settings block it. Tell the user their IT team has to allow PowerShell scripts for their account. Stop here.
- When a check can't find what Scoop installed, tell the user to quit this app completely, open it again, and paste this prompt again. Stop here.
- When PowerShell refuses to run `npm` because running scripts is disabled, run `npm.cmd` in its place.

In Codex, when the sandbox blocks a command, such as a download or an install, ask to run that one command outside the sandbox. Codex then asks the user to approve it.

When Codex's automatic review refuses a command, tell the user in everyday words what the command does and what risk the review gave. Ask them to reply "I approve" when they're happy to go ahead. Once they do, ask to run the same command again.

Before step 1, tell the user what you're about to install, in these words. Then go on to step 1 without waiting for a reply.

> AI That Works is a set of tools and skills that we provide to make it easier to get AI to work for you. I'll install it as a plugin, so its tools and skills update automatically.
>
> It needs two free programs, which I'll install if you don't have them yet:
>
> - **Node** runs the plugin's tools.
> - **Git** lets your AI app download the plugin's updates.
>
> If you're curious about what's inside, you can see every skill at https://useaithatworks.com/skills/

1. Check the licence key with AI That Works:
   - macOS: `curl -sS -w '\n%{http_code}' -H "Authorization: Bearer <KEY>" https://app.useaithatworks.com/api/licence`
   - Windows: `curl.exe -sS -w "\n%{http_code}" -H "Authorization: Bearer <KEY>" https://app.useaithatworks.com/api/licence`

   It prints AI That Works' answer, then a number on its own line:
   - 200: the key works. Save it, then go to step 2:
     - macOS: `mkdir -p ~/.aithatworks && printf '%s\n' '<KEY>' > ~/.aithatworks/key && chmod 600 ~/.aithatworks/key`
     - Windows: `New-Item -ItemType Directory -Force -Path "$HOME\.aithatworks" | Out-Null; Set-Content -Encoding ascii -Path "$HOME\.aithatworks\key" -Value '<KEY>'`
   - 403: tell the user their AI That Works licence has ended, and that they can renew it at https://club.useaithatworks.com/join/. Stop here.
   - When the number is anything other than 200 or 403, the check failed. Show the user exactly what the command printed, then stop.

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

5. Install the plugin only in the app you're running in, Claude Code or Codex. Leave the other app as it is.

   You install the plugin with your app's command, which is `claude` for Claude Code and `codex` for Codex. A computer with only the desktop app can lack that command, so check for it first. If you're running in Claude Code, run `claude --version`. If you're running in Codex, run `codex --version`. When it prints a version, skip the list below and install the plugin. Otherwise, install the command with the line for your app and system:
   - Claude Code on macOS: run `curl -fsSL https://claude.ai/install.sh | bash`. The installer puts `claude` in `~/.local/bin` and leaves PATH as it is. When `~/.zshrc` lacks the line `export PATH="$HOME/.local/bin:$PATH"`, add it. For the rest of this install, run `~/.local/bin/claude` in place of `claude`. Then run `~/.local/bin/claude --version`.
   - Claude Code on Windows: run `scoop install claude-code`. Then run `claude --version`.
   - Codex on macOS: run `curl -fsSL https://chatgpt.com/codex/install.sh | sh`. The installer puts `codex` in `~/.local/bin` and adds that folder to `~/.zshrc`. For the rest of this install, run `~/.local/bin/codex` in place of `codex`. Then run `~/.local/bin/codex --version`.
   - Codex on Windows: run `scoop install codex`. Then run `codex --version`.

   Once your app's command prints a version, install the plugin with the steps for your app:
   - Claude Code: run `claude plugin marketplace add zellwk/aithatworks-plugins`, then `claude plugin install atw@aithatworks`. Then download the user's skills, so they work from the first session:
     1. Run `claude plugin list --json`, and read `installPath` from the entry whose `id` is `atw@aithatworks`.
     2. Run `node "<installPath>/licence/reconnect.js"`. Use the same command on macOS and Windows.
     3. When it prints that AI That Works is active, the skills are installed. When it also gives the time the user's trial ends, tell the user that time. Then continue.
     4. When it prints that the request to AI That Works failed, run it once more. When it fails again, show the user the error it prints, and tell them that setup works now. Tell them the rest of their skills download when they next start Claude Code, and work from the session after that. Then continue.
   - Codex: run `codex plugin marketplace add zellwk/aithatworks-plugins`, then `codex plugin marketplace upgrade aithatworks`, then `codex plugin add atw@aithatworks`. Run all three outside the sandbox, even when AI That Works is already installed, because the upgrade is what brings an older copy up to date. The first time Codex runs a plugin command on a computer, it downloads its plugin catalog, which takes 2 to 3 minutes. Before you run these, tell the user the install can take a few minutes, and wait for each command to finish.
   When the marketplace is already added, go on to the next command.

6. End with a message that tells the user to start a new session and type "Set up AI That Works". Always include that phrase, even when a command you ran already told you to mention a new session. On Windows, when this run installed anything with Scoop, that session has to start in a freshly opened app, because the app reads the new PATH only when it opens:
   - In a desktop app, tell the user to quit the app and open it again.
   - In a terminal, tell them to close this window and run `claude` or `codex` in a new one.
