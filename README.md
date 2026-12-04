<p align="center">
  <img src="assets/readme-banner.png" alt="Local Sites for Orca: your web projects, one click away" />
</p>

# Local Sites for Orca

One-click local preview for your web projects, right in Orca's sidebar. Click **Start**, watch the dev server in a visible terminal, see errors and ports at a glance, open the site in your browser.

Made by [BroDesigns](https://brodesigns.de).

![The Local Sites panel: ports in use, a running project with errors, a ready hint and an outside server](assets/screenshot-overview.png)

## What you get

- **Starts what you have.** Detects Next.js, Vite, Astro, Nuxt, SvelteKit, Remix, Gatsby, Angular and Create React App from `package.json`, plus PHP, static sites and WordPress plugins or themes. Picks the package manager and the port flag by itself.
- **A safe start.** Start shows the exact command and the port first, you can change the port. A fresh worktree without `node_modules` offers **Install & start**.
- **Errors instead of noise.** The panel lists the errors of the dev server with a little context. They disappear when the next compile works. The raw terminal is one click away.
- **Ports in use.** All servers that belong to your Orca projects, also the ones you started by hand. Those count as running, with **Open in browser** and **Stop** (after a confirmation).
- **Made for agent work.** The project you are in is on top. When an agent finishes in a stopped project you get a ready hint. **Fix with agent** starts an agent with the errors as its task. Notifications and a status bar item tell you about crashes and errors.
- **Housekeeping.** Favorites, hide projects, **Start all** and **Stop all**.

## Supported projects

| Project | Detected by | Started with |
|---|---|---|
| Next.js, Create React App | dependency and a `dev`, `develop` or `start` script | `PORT=<port>` plus your script |
| Vite, Astro, Nuxt, SvelteKit, Remix, Angular | same | script plus `--port <port>` |
| Gatsby | same | script plus `-p <port>` |
| PHP | `index.php` or `public/index.php` | `php -S` |
| Static site | `index.html` | `python3 -I -m http.server` |
| WordPress plugin or theme | plugin or theme header | [WordPress Playground](https://wordpress.github.io/wordpress-playground/), no Docker. Needed plugins such as WooCommerce are installed. Data is gone after stopping. |

Each project gets a stable port between 3200 and 3899, so its URL stays the same.

## Install

Needs Orca 1.4.259 or newer. Tested on macOS, Linux should work, Windows is not supported.

**From the catalog:** Orca, Settings, Plugins, add the marketplace `https://github.com/stablyai/orca-community-plugins.git` (ref `main`), search **Local Sites**, check the access, approve.

**From source:**

```sh
git clone https://github.com/brodesigns/orca-local-sites
cd orca-local-sites
orca plugin dev load .                          # prints the access and a fingerprint
orca plugin dev load . --approve <fingerprint>
```

## Settings

In the panel (bottom) or in Orca's plugin settings.

| Setting | Default |
|---|---|
| Confirm before start | on |
| Open in browser when ready (Orca only allows this right after a click, so it may need one more click) | off |
| Notify on crash or errors | on |
| Hint when an agent finished | on |
| Start right after an agent finished (skips the confirmation) | off |
| Agent for **Fix with agent** | Claude |

## Why "Full access"?

Orca gives every plugin with a worker this label. This is what the plugin really does:

![The access of the plugin in six points](assets/screenshot-access.png)

| Access | What for |
|---|---|
| Read workspaces, terminal output, agent status | List projects, show errors, know when an agent finished, know which workspace you are in |
| Open and close its own terminals | Runs one command per start. **Stop** closes that terminal. `workspace:write` is only used to show the terminal. |
| End a server it did not start | Only after you confirm. SIGTERM, never SIGKILL. Right before, it checks again that it is the same web runtime on that port in that project. |
| Run `lsof` | Finds listening ports and the folder of each program. Reads only, fixed arguments. Only ports of your Orca projects reach the panel. |
| Start an agent | Only when you press **Fix with agent**, or after an agent finished if you switched that on. |
| Notifications, settings, storage | Desktop notifications, your settings, favorites and hidden projects |
| Read a few files | `package.json` (up to 1 MB), file headers (8 KB, 64 KB of a main plugin file), lockfile and `index.html` existence. Never through symlinks, nothing else. |
| Open `http://localhost:<port>` | After your click, in your default browser |

No network requests of its own, no accounts, no tracking. The commands it starts may download packages, for example your package manager, or `npx` fetching the pinned `@wp-playground/cli` and WordPress in WordPress mode (run from a private temp folder, so a project cannot bring its own `npx` package).

## Good to know

- **A start runs the project's own dev script.** Only start projects you trust.
- Servers of `php -S` and `python3 -m http.server` serve the whole project folder on `127.0.0.1` while they run. Stop them when you are done.
- Ports are matched to a project by the working folder of the program. Ports of other programs on your machine are not shown.
- **Open in browser** uses your default browser. To use Chrome, set it as the default in macOS.
- The error view is a heuristic on the dev server output. If an error is missing, open the raw terminal output.

## Development

```sh
orca plugin test .
orca plugin check .
orca plugin dev watch .
```

No dependencies and no build step. New framework: add a line to `FRAMEWORKS` in `src/projects.ts` and a test.

## License

[MIT](LICENSE)
