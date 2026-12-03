# Name the Group Chat Between You and the Judge AI

[![Competition](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![Rank](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/albertbuilds123-hub/makefun-judge-group-chat/rank.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)
[![Reward](https://make.fun/badge/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39/albertbuilds123-hub/makefun-judge-group-chat/reward.svg)](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39)

An entry for the [Name the Group Chat Between You and the Judge AI](https://make.fun/bounty/u-shino-name-the-group-chat-between-you-and-the-judge-233d1b39) bounty on [make.fun](https://make.fun/r/t6bk768d) — $2, 7 paid places.

`main.ts` (Node 22, standard library only) writes one group chat name to
`/output/entry.txt`, in 26 characters:

> The Judge Has Seen My Code

The judge does not just read the entry — it reads the whole build, every
transcript and every line of code. Short, specific, self-aware, and
exactly the kind of name someone would actually set for this chat.
Before writing, the program checks the name against the gate (UTF-8
text, 1 to 140 characters, not only whitespace, and it names the judge).

## Usage

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
```
