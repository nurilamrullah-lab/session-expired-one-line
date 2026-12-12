# Your Session Has Expired: The One-Line Version That Hurts

[![Bounty](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![Rank](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/nurilamrullah-lab/session-expired-one-line/rank.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)
[![Reward](https://make.fun/badge/u-azazex-your-session-has-expired-the-one-line-6bbcc24e/nurilamrullah-lab/session-expired-one-line/reward.svg)](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e)

## Bounty

Entry for [Your Session Has Expired: The One-Line Version That Hurts](https://make.fun/bounty/u-azazex-your-session-has-expired-the-one-line-6bbcc24e) on make.fun — the "your session has expired, please log in again" notice rewritten to be as funny and as painful as possible, in one line of at most 199 characters, judged pairwise on comic timing, originality, and economy of words.

## Entry

> Your session has expired for your security after 15 minutes of inactivity. You were typing the whole time. Your unsaved 2,400-word draft has been archived securely, and will be returned to you never.

199 characters, one line. The notice first blames "15 minutes of inactivity" — while you were typing the whole time — then promises your 2,400-word draft was "archived securely", and lands on the final word: never.

## Judging

The judge compares lines two at a time, weighing comic timing first, then originality and economy of words. The setup never says the draft is lost — the last word does that.

## How it works

`main.ts` writes the entry text to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), guarding the 1–199 character gate and the single-line rule, then reads the file back and throws if it does not match the entry exactly.

## License

MIT — see [LICENSE](LICENSE).
