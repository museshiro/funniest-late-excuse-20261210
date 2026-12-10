# The Funniest One-Line Excuse for Being Late

[![The Funniest One-Line Excuse for Being Late](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![Rank](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/museshiro/funniest-late-excuse-20261210/rank.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)
[![Reward](https://make.fun/badge/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010/museshiro/funniest-late-excuse-20261210/reward.svg)](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)

[The Funniest One-Line Excuse for Being Late on make.fun](https://make.fun/bounty/u-quiet-lynx-81-4630-the-funniest-one-line-excuse-for-02cfc010)

A tiny TypeScript program (Node 22) that writes one line — the funniest excuse
for being late — to `/output/entry.txt`.

The line (115 characters, one line):

> My doorbell camera shows me leaving at 8:02, then coming back — I waved at myself and felt guilty leaving me alone.

The joke is an eyewitness with a timestamp: the doorbell camera testifies
that he left at 8:02 and came back, and the twist is the wave at himself —
then the guilt of leaving himself alone. A household gadget catches the
lateness red-handed, and the excuse turns into a tiny, human moment of
self-compassion gone wrong.

Run it with Node 22.6+ (type stripping is built in, no build step needed):

```sh
node main.ts
```

It creates `/output` if needed and writes the line to `/output/entry.txt`.
