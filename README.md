# Chrome for OpenClaw

Run browser tasks against a dedicated Google Chrome profile on your Linux desktop, using an already installed `agent-browser` CLI over the Chrome DevTools Protocol (CDP).

## Recommended: bundled skill

Everything the agent needs to read is in [skill/](skill/). The browser, CLI and desktop are host prerequisites, not installed by the skill. No companion skill is needed.

1. Read [SKILL.md](skill/SKILL.md) and review the [local launcher](skill/chrome_for_openclaw.sh.txt).
2. Approve starting a dedicated Chrome profile on your graphical desktop. From the checkout, as your normal desktop user:

   ```bash
   bash skill/chrome_for_openclaw.sh.txt --approved
   ```

3. After it reports CDP ready, connect to port 9222:

   ```bash
   agent-browser --cdp 9222 open https://example.com
   agent-browser --cdp 9222 snapshot -i
   ```

The launcher opens a blank page and uses a dedicated persistent profile. It does not run with elevated privileges, install software, import regular Chrome logins, or stop any existing browser. It refuses a busy port or profile. CDP stays on localhost; never expose it. Close the dedicated browser window normally when done.

## Legacy host setup

The root `chrome_for_openclaw.sh` is a separate legacy administrator utility, **not included in the skill package**. Its install and removal modes modify system packages and desktop configuration, and its restart mode stops Chrome for the configured profile and port. Review it before running locally; do not use it from the skill. Most users should use the bundled launcher above instead.

## Licenses

The launcher is MIT-licensed; see [LICENSE](LICENSE). Bundled reference documentation is adapted from Vercel Labs' agent-browser documentation and licensed under [Apache 2.0](skill/REFERENCES-LICENSE.txt).
