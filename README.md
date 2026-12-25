# AI-Native SDLC skills (archived)

This repo is no longer updated. Four of its skills have moved to **[asaf-shitrit/skills](https://github.com/asaf-shitrit/skills)**, where they are shorter, corrected and maintained.

| Here | Now |
|---|---|
| `sdlc-feedback-loop` | [`feedback-loop`](https://github.com/asaf-shitrit/skills/tree/main/skills/feedback-loop) |
| `sdlc-hooks` | [`write-hooks`](https://github.com/asaf-shitrit/skills/tree/main/skills/write-hooks) |
| `sdlc-claude-md` | [`claude-md`](https://github.com/asaf-shitrit/skills/tree/main/skills/claude-md) |
| `sdlc-agent-evals` | [`agent-evals`](https://github.com/asaf-shitrit/skills/tree/main/skills/agent-evals) |

To switch, in Claude Code:

```
/plugin marketplace add asaf-shitrit/skills
/plugin install asaf-skills@asaf-shitrit-skills
/plugin uninstall ai-native-sdlc@ai-native-sdlc-skills
```

The other seven stay here as they were: `ai-native-sdlc`, `sdlc-intent`, `sdlc-spec`, `sdlc-plan`, `sdlc-parallel-work`, `sdlc-pr-review` and `sdlc-close-loop`.

**If you still use `sdlc-hooks` from this repo:** it says any non-zero exit code blocks an action. Only exit code 2 does. Its release example also doesn't work as written. Both are fixed in `write-hooks`.

## Credit and license

Adapted from Anthropic's [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook) by Louis Claxton. Unofficial, and not affiliated with or endorsed by Anthropic. See [NOTICE](NOTICE.md). The [MIT license](LICENSE) covers this repo's own contents, not the method.
