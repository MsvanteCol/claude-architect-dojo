# Architect Dojo

Unofficial practice app for the **Claude Certified Architect – Foundations** exam.

**Live:** https://msvantecol.github.io/claude-architect-dojo/

## Features

- 147 scenario-based questions across the five exam domains, tagged Beginner / Intermediate / Advanced
- 15-question practice sessions (mixed, per domain, missed, unseen), with an explanation for every option
- Daily challenge, notebook (bookmarks), streaks and progress by domain, scenario and difficulty
- Timed mock exam: 60 questions, 120 minutes, drawn by domain weight, with an estimated scaled score
- Progress is stored in the browser (`localStorage`) only; no backend, no tracking

## Exam domains

| # | Domain | Weight |
|---|---|---|
| 1 | Agentic Architecture & Orchestration | 27% |
| 2 | Tool Design & MCP Integration | 18% |
| 3 | Claude Code Configuration & Workflows | 20% |
| 4 | Prompt Engineering & Structured Output | 20% |
| 5 | Context Management & Reliability | 15% |

## Adding questions

Questions live in [`questions.json`](questions.json), one object per line:

```json
{"id":"A01","d":1,"s":1,"l":1,"q":"Question text","o":["A","B","C","D"],"a":0,"why":"Why the answer is right","x":["","Why B is wrong","Why C is wrong","Why D is wrong"]}
```

| Field | Meaning |
|---|---|
| `d` | Domain 1–5 |
| `s` | Scenario 1–6: support agent, code generation, multi-agent research, developer productivity, CI/CD, data extraction |
| `l` | Difficulty 1 = Beginner, 2 = Intermediate, 3 = Advanced |
| `a` | Index of the correct option (options are shuffled at runtime) |
| `x` | Note per option; empty string for the correct one |

## Run locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

(`fetch` of `questions.json` does not work from `file://`.)

## Disclaimer

Not affiliated with or endorsed by Anthropic. The questions are original, written from public study guides and
Anthropic's public documentation. They are not real exam questions, and some answers may differ from the official exam.

## License

[MIT](LICENSE)
