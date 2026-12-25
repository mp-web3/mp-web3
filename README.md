## How do you know the agent fixed the bug?

I built [Qualito](https://github.com/mp-web3/qualito) to track what happens during a Claude Code session. [One of its checks](https://github.com/mp-web3/qualito/blob/b5c6bd8728e7ede173499049e97a61c33b9c81e8/src/qualito/core/evaluator.py#L61-L66) gives an agent credit for using at least three different tools. A single edit might fix the bug. Ten tools could leave it untouched.

That’s why I’m interested in the link between observability and evaluation. For a bug fix, the evidence I’d want is a test that fails on the original code and passes with the patch.

### Other tools I built for my own work

- [Jarvis](https://github.com/mp-web3/jarvis-v3) lets me talk to Claude Code. Speech recognition and playback run on my Mac. The tricky part was [telling a pause from the end of a sentence](https://github.com/mp-web3/jarvis-v3/blob/1fb70d32987fa0cc4c55ea805215248357e4be11/jarvis/pipeline.py#L149-L194).
- [Claude Starter Kit](https://github.com/mp-web3/claude-starter-kit) packages my setup for keeping tasks and context across sessions, with [checks before commands run](https://github.com/mp-web3/claude-starter-kit/blob/main/scripts/global-guard.py).

I work on trading software at [Propeller Heads](https://github.com/propeller-heads). If your team still checks something by hand after the software says it’s done, I’d love to hear what you look for. [Find me on LinkedIn](https://www.linkedin.com/in/mattia-papa/).
