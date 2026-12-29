# Vildai

Vildai is a Mac app for making physical things, such as a table, a lamp or a case, with a coding agent like Claude Code or Codex. You ask for the thing in a chat. The agent writes the design. Vildai turns it into a 3D model, checks the sizes, and can show you how to build it, step by step.

![The Vildai window: a chat asks for wider slats, and the new coffee table is shown beside it with its parts and sizes](images/chat.png)

Vildai is a free beta. Quinta, an indie lab, makes it. There is more to see at [vildai.dev](https://vildai.dev).

Here you find the [download and the release notes](https://github.com/quinta-lab/vildai/releases), and the [issue list](https://github.com/quinta-lab/vildai/issues). Vildai's source is not here yet. It comes later.

## What you need

- A Mac with Apple silicon (M1 or later). There is no version for Intel Macs, Windows or Linux.
- macOS 15 or later. Vildai may open on an older macOS, but we haven't tested that.
- At least one coding agent from this list, installed and signed in: [Claude Code](https://claude.com/product/claude-code), [Codex](https://developers.openai.com/codex/cli), [Cursor CLI](https://cursor.com/cli), [Grok Build](https://docs.x.ai/build/overview), [OpenCode](https://opencode.ai), [Antigravity](https://antigravity.google/docs/cli-install), [Pi](https://pi.dev/), [omp](https://omp.sh), [fx](https://fx.sh), [Hermes Agent](https://github.com/NousResearch/hermes-agent) or [Devin CLI](https://docs.devin.ai/cli).

The agent uses the plan or API key that you already have. Vildai is free and does not sell tokens.

## Install

### Download

1. Open the [release page](https://github.com/quinta-lab/vildai/releases) and download the file that ends in `.dmg`. If Safari asks whether to allow downloads, click **Allow**.
2. Optional: check that the file is the one we published. Open Terminal and run this command, with the name of your file:

   ```sh
   shasum -a 256 ~/Downloads/Vildai_0.17.0-preview.1_aarch64.dmg
   ```

   Compare the result with the SHA-256 in the release notes. If they differ, delete the file.
3. Open the `.dmg` file and drag Vildai to the Applications folder. Then eject the Vildai disk. Always open Vildai from Applications, or it can't update itself.

### Open it for the first time

macOS blocks the first start, because Apple has not checked this app. That check is called notarization, and it needs an Apple developer account, which we don't have yet.

[Apple warns](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac) that opening an app this way is the most common way that a Mac gets malware. Do it only if you downloaded Vildai from the release page above and you trust us. You can also wait for a version that Apple has checked.

These steps are for macOS 15 and later:

1. Open Vildai from the Applications folder. macOS says **"Vildai" Not Opened**. Click **Done**. Don't click the blue **Move to Trash** button.
2. Choose Apple menu > **System Settings**, then click **Privacy & Security** in the sidebar.
3. Scroll down to **Security**. Next to the message about Vildai, click **Open Anyway**. The button is there for about an hour after you try to open the app.
4. A second window asks **Open "Vildai"?** Click **Open Anyway** again, not **Done**. Then enter the name and password of an administrator of this Mac.

After that, Vildai opens like any other app. If your Mac allows only apps from the App Store, the first window has other words and an **OK** button. The next steps are the same. On a Mac that your work or school manages, **Open Anyway** may be missing.

You don't have to turn off any security setting for the rest of your Mac. If a guide tells you to do that for Vildai, it is not from us.

### Start

If you have no agent yet, Vildai shows how to install Claude Code. Copy the command, run it in the Terminal app, and come back to Vildai. It finds the agent by itself and asks you to sign in when you send your first message.

Click **Open a folder** and choose or make a folder for your project. Vildai asks if you trust it, because settings in a folder from someone else can run commands on your Mac. Then choose an agent and send a message. For example: "Design a wall shelf for books, 800 mm wide, from pine boards."

If Vildai doesn't find your agent, open **Settings > Providers**. It shows which agents Vildai found, with a setup guide for each one that is missing.

Git is optional. Vildai uses it to show changes and history. To get it, open **Changes** and click **Install Git…**. This installs Apple's command line tools, and you don't need an Apple account.

## What it can do

- **Design things.** An agent writes a Design, a text file with sizes, parts, joins and checks. Vildai's own CAD engine builds it and measures it. You get a 3D model, pictures, drawings, a cut list and a materials list. When the agent guesses a size, it can mark the guess and give the reason.
- **Show how to build it.** A Design with steps has a **Build steps** button. The model comes together one step at a time.

  ![Build steps: step 8 of 9 glues the slats on the rails, with the tools and the parts it needs](images/build-steps.png)
- **Open 3D files.** Vildai draws STEP, STL, 3MF, OBJ, GLB, glTF and Blender files in the chat. You can turn a model and take it apart.
- **Talk about one part.** Click a part and choose **Ask about this**, or open a picture, press **Point at an area** and drag a box.
- **Plan with your own tools.** Put your tools in **My tools**, in the sidebar, and an agent can plan around them.
- **Run agents side by side.** Each chat is a tab, and you can split the window. You can also edit files, use a terminal and review changes in Git.

Chats with Claude Code, Codex, Cursor, Grok Build, Antigravity, fx, Hermes Agent and Devin have Vildai's design tools from the start. OpenCode, Pi and omp use the `vildai` command instead, and can design and build too. To let an agent fill your materials list and change your tools, use Claude Code, Codex, Cursor, OpenCode or Pi, and connect it in **Settings > Connect assistants**.

## What to expect from a beta

- There are bugs, and things will change. Keep a backup of projects that matter.
- A check tests only what the Design asks for. Measure, and use your own judgement, before you cut, buy or load anything. Vildai can't tell whether a thing tips over, so fix tall furniture to the wall.
- An agent can change files and run commands on your Mac, as it can in a terminal. Read what it asks before you allow it. In **Supervised**, Claude Code, Codex and omp ask before they change files or run commands. Other agents follow their own rules, and Pi never asks. For omp you need a current version: run `omp update`.
- We have tested OpenCode, Antigravity and Hermes Agent less than the other agents.
- From Blender files, Vildai reads the most common modifiers. It names the ones that it can't apply, such as a Boolean cut.
- There is no Vildai app for phones yet, and Vildai can't run agents on another computer yet.

## Updates

Vildai looks for a new version when it starts and every four hours. **Settings > General** shows your version and the result.

When there is a new version, an **Update to** button appears in the sidebar and in **Settings > General**. Click it. Vildai downloads the new version, checks that it comes from us, installs it and opens again. You don't have to repeat the steps for the first start.

If another person installed Vildai on this Mac, or you are not an administrator, macOS asks for the name and password of an administrator. That window has the title **osascript** and says "Vildai needs an administrator to install its update."

You can also install a new version by hand:

1. Quit Vildai.
2. Download the new `.dmg` from the [release page](https://github.com/quinta-lab/vildai/releases).
3. Drag the new Vildai to the Applications folder and click **Replace**.

macOS then blocks the first start again, and the steps are the same.

Your chats, settings and projects stay. After every update, macOS may ask again for access to your folders.

## Privacy

Vildai has no analytics, sends no crash reports and has no accounts of its own. Your chats, notes and tool list are on your Mac. The app connects to these services:

| Who | When | What for |
|---|---|---|
| The company behind your agent | When you use the agent | The agent runs on your Mac and sends your messages, and the files it reads, to its own service. The rules of that service apply. Vildai also uses the agent for small jobs, such as chat titles. |
| Anthropic, OpenAI, OpenCode, Devin | While the app is open, for the agents you use | To show how much of your plan is left. Vildai uses the sign-in that the agent has saved on your Mac. |
| npm (`registry.npmjs.org`) | When the app starts | To see if there is a new version of Claude Code, Codex, OpenCode or Pi, if you have them. |
| GitHub | After you open the Inbox, use an automation that needs it, or link a chat to an issue or a pull request | To show issues and pull requests, and what is new in them. Vildai asks through the GitHub CLI (`gh`), with your sign-in. It also loads profile pictures. |
| GitLab, Linear, Jira, Azure DevOps | Only after you connect one | To show your issues and pull requests. |
| `vildai.dev` | When the app starts and every four hours | To look for a new version of Vildai. The request has no name or ID in it. Like any website, the server sees your IP address. |

MCP servers that you add to an agent have connections of their own.

The tokens for GitLab, Linear, Jira and Azure DevOps are in files in Vildai's data folder that only your macOS user can read. They are not in the Keychain. **Disconnect** deletes the token.

## Where your data is

| What | Where |
|---|---|
| Your projects and Designs | In your own project folders |
| Chats, notes, tools, settings, tokens | `~/Library/Application Support/com.vildai.desktop/` |
| Log | `~/Library/Logs/Vildai/` |

## Remove Vildai

If you used **Settings > Connect assistants**, disconnect first. Connect adds things to your agents that stay when you delete the app.

1. In **Settings > Connect assistants**, click **Disconnect** for each assistant.
2. On the same page, under **vildai command**, click **Remove**.
3. Quit Vildai and move it from the Applications folder to the Trash.
4. To delete your chats, notes, tools, settings and tokens, delete these. The Library folder is hidden: in Finder, choose **Go > Go to Folder** and paste the path. You can't undo this after you empty the Trash.
   - `~/Library/Application Support/com.vildai.desktop/`
   - `~/Library/Logs/Vildai/`
   - `~/Library/Caches/ai.vildai.app/`, if it is there
   - `~/Library/Preferences/ai.vildai.app.plist`

Your projects stay where they are.

<details>
<summary>What Connect adds, and how to remove it by hand</summary>

If you have already deleted the app, remove these yourself.

- The `vildai` command: a link at `~/.local/bin/vildai`.
- A folder named `vildai` with a skill, in the folder of each agent that you connected:

  | Agent | Skill | Entry that runs when a session starts |
  |---|---|---|
  | Claude Code | `~/.claude/skills/vildai/` | `SessionStart` in `~/.claude/settings.json` |
  | Codex | `~/.codex/skills/vildai/` | `SessionStart` in `~/.codex/hooks.json` |
  | Cursor | `~/.cursor/skills/vildai/` | `sessionStart` in `~/.cursor/hooks.json` |
  | OpenCode | `~/.config/opencode/skills/vildai/` | None |
  | Pi | `~/.pi/agent/skills/vildai/` | None |

In the settings files, delete only the entry with the text `skill session-start --agent`. The other entries are not from Vildai. An entry that you leave behind does nothing once the command is gone.

If you moved an agent's settings folder, for example with `CLAUDE_CONFIG_DIR` or `CODEX_HOME`, look there instead.

</details>

## Report a problem

[Open an issue](https://github.com/quinta-lab/vildai/issues/new/choose). Issues are public, so leave out tokens, private file names and anything else that you don't want others to read.

For a security problem, don't open an issue. Follow [SECURITY.md](SECURITY.md).

## Thanks and licence

Vildai is a fork of [MonoCode](https://github.com/hardbeat920/monocode) by Nick (hardbeat920). Thank you to Nick and to everyone who contributed to MonoCode.

The licence is [MIT](LICENSE). [NOTICE](NOTICE) lists the other software in the app.

Vildai is not affiliated with, endorsed by or sponsored by the makers of the agents that it runs. Their names and logos are trademarks of their owners.
