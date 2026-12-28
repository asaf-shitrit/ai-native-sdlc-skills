# AI-Native SDLC skills (archived)

This repo is no longer updated. Two of its skills live on in **[asaf-shitrit/skills](https://github.com/asaf-shitrit/skills)**. Two more were rewritten there and later removed, so those links go to their last version.

| Here | Now |
|---|---|
| `sdlc-feedback-loop` | [`feedback-loop`](https://github.com/asaf-shitrit/skills/blob/23060b6/skills/feedback-loop/SKILL.md), last version, no longer maintained |
| `sdlc-hooks` | [`write-hooks`](https://github.com/asaf-shitrit/skills/blob/23060b6/skills/write-hooks/SKILL.md), last version, no longer maintained |
| `sdlc-claude-md` | [`groom-docs`](https://github.com/asaf-shitrit/skills/tree/main/skills/groom-docs), which covers all docs, `CLAUDE.md` included |
| `sdlc-agent-evals` | [`agent-evals`](https://github.com/asaf-shitrit/skills/tree/main/skills/agent-evals) |

To switch, in Claude Code:

```
/plugin marketplace add asaf-shitrit/skills
/plugin install asaf-skills@asaf-shitrit-skills
/plugin uninstall ai-native-sdlc@ai-native-sdlc-skills
```

The other seven stay here as they were: `ai-native-sdlc`, `sdlc-intent`, `sdlc-spec`, `sdlc-plan`, `sdlc-parallel-work`, `sdlc-pr-review` and `sdlc-close-loop`.

**If you still use `sdlc-hooks` from this repo:** it says any non-zero exit code blocks an action. Only exit code 2 does. Its release example also doesn't work as written. Both are fixed in the last version of [`write-hooks`](https://github.com/asaf-shitrit/skills/blob/23060b6/skills/write-hooks/SKILL.md).

## Credit and license

Adapted from Anthropic's [The AI-Native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook) by Louis Claxton. Unofficial, and not affiliated with or endorsed by Anthropic. See [NOTICE](NOTICE.md). The [MIT license](LICENSE) covers this repo's own contents, not the method.
