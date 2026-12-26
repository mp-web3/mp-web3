## How much work can we reliably delegate to AI?

I’m Mattia, an AI engineer at [Propeller Heads](https://github.com/propeller-heads). I build agents and workflows to expand what one person can accomplish. I use them to review code, prepare releases and write operational reports.

For pull requests, I give one agent the diff and ask another to verify the findings. I decide which issues need a fix. I’ve built a personal framework around these workflows so I can reuse checks and carry context across repositories. It’s made me much more productive and helped me avoid correcting the same mistakes over and over.

### Open-source tools I built for my own work

- **[Claude Starter Kit](https://github.com/mp-web3/claude-starter-kit)** carries context between sessions and [checks commands before they run](https://github.com/mp-web3/claude-starter-kit/blob/546c72c57357d07c6e62cb0daa0937dd6d347ba4/scripts/global-guard.py#L86-L93). One rule blocks `git add .env` before it can stage a file that may contain credentials.
- **[Qualito](https://github.com/mp-web3/qualito)** tracks Claude Code sessions. A synthetic bug-fixing session scored 100/100 after the agent only read files. [One check](https://github.com/mp-web3/qualito/blob/b5c6bd8728e7ede173499049e97a61c33b9c81e8/src/qualito/core/evaluator.py#L61-L66) rewards using three different tools. For a bug fix, I’d want a test that fails before the patch and passes after it.
- **[Jarvis](https://github.com/mp-web3/jarvis-v3)** lets me talk to Claude Code. Speech recognition and playback run on my Mac. The tricky part was [telling a pause from the end of a sentence](https://github.com/mp-web3/jarvis-v3/blob/1fb70d32987fa0cc4c55ea805215248357e4be11/jarvis/pipeline.py#L149-L194).

What do you still check by hand after an agent says it’s done? Email me at [hello@mattiapapa.dev](mailto:hello@mattiapapa.dev), [connect on LinkedIn](https://www.linkedin.com/in/mattia-papa/) or [visit my website](https://mattiapapa.dev/).
