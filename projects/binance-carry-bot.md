# Binance Carry Bot

**Stack:** Python

<!-- Entries below are drafted from private repositories by the portfolio agent
     and published only after review. Source code is not public. -->

<!-- portfolio:overview -->

> Automated carry-trade execution that promotes or demotes itself based on its own history

## What it is

Carry trades on perpetual futures require constant monitoring and honest self-assessment — two things humans do inconsistently. This bot runs the full loop: it executes trades, records its own track record, and uses that record to decide how much autonomy it deserves next. It is built for a solo operator who wants systematic discipline without a manual review step.

## How it works

1. Scans perpetual futures markets for carry opportunities based on funding-rate differentials.
2. Opens and manages positions according to its current operating tier.
3. Logs every trade outcome to a structured internal track record.
4. Reads its own performance history to evaluate whether results justify its current level of autonomy.
5. Promotes itself to wider position limits when the record supports it, or demotes itself when it does not.
6. Continues the cycle without requiring manual intervention between iterations.

## What makes it interesting

- Self-promotion mechanism: the bot earns expanded trading authority by passing its own performance thresholds, removing the need for manual tier reviews.
- Track-record-driven decision loop: strategy parameters are derived from the bot's logged history rather than fixed configuration, so the system adapts to its own demonstrated reliability.
- Autonomous demotion as a safeguard: a poor run shrinks the bot's footprint automatically, bounding drawdown without an operator stepping in.
- Single-operator design: the architecture assumes no team approval layer, so every guardrail is enforced in code.

## Stack

Python

<!-- /portfolio:overview -->

## Recently shipped

<!-- portfolio-entry:binance-carry-bot/commit/944f5ff -->
### A trading arm that earns its own promotion

Before a new strategy is allowed near real positions, it spends time in a shadow mode — watching the market, logging what it would have done, and building a record. When that record is strong enough, the system promotes the arm automatically. When it is not, the system undoes the promotion itself. Nobody sets a calendar reminder to check; the feedback loop is closed entirely inside the bot.

The practical consequence is that every strategy earns its place through evidence rather than assumption, and the cost of being wrong about a new idea is a few forecasts, not a live position gone the wrong way.

- New strategies run in forecast-only mode before touching live positions
- Automatic promotion and automatic rollback, both driven by evidence
- No human intervention needed to approve or reject a new trading arm

<sub>Python · Binance API · Telegram</sub>
<!-- /portfolio-entry:binance-carry-bot/commit/944f5ff -->

<!-- portfolio-entry:binance-carry-bot/commit/f06eac7 -->
### A bot that reads its own track record and decides what to do next

Once a day, the bot reviews its own trading history — every position it opened, every one it declined, and the reasoning behind each call — and produces a plain verdict on what that evidence suggests. This is the kind of reflective audit a disciplined human trader would do over coffee on a Sunday morning, except it runs automatically and without anyone sitting down to do it.

The value is in closing a loop that most automated systems leave open: the bot is not just acting on the market, it is accountable to its own past behavior, and the output is actionable rather than decorative.

- Daily self-review pass surfaces patterns a human would otherwise miss
- Conclusions drawn from the bot's own logged evidence, not external signals

<sub>Python · Telegram</sub>
<!-- /portfolio-entry:binance-carry-bot/commit/f06eac7 -->
