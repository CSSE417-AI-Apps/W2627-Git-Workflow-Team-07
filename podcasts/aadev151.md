# Podcast Candidates for Lab 1 (aadev151)

Theme: **trading and markets.** One show publishes its own transcript files. The other is audio only, so we'd transcribe it with Whisper.

Checked on 2026-12-03 by downloading each show's RSS feed and counting `<item>` and `<podcast:transcript>` tags.

---

## 1. Top Traders Unplugged

- **Link:** https://www.toptradersunplugged.com/ ([Apple Podcasts](https://podcasts.apple.com/us/podcast/top-traders-unplugged/id888420325))
- **RSS feed:** https://feeds.captivate.fm/top-traders-unplugged/
- **Host:** Niels Kaastrup-Larsen
- **Why it's interesting to search:** Long-form interviews with hedge fund managers, CTAs, and macro traders, plus regular round-tables (the "Systematic Investor" series) about trend following. The same ideas, like crisis alpha, drawdowns, position sizing, and volatility, come up across 12 years of episodes. That makes good questions possible, such as "How have guests explained trend following's bad years?" or "What do different managers say about risk of ruin?"
- **Transcript source and format:** Published transcripts are linked in the RSS feed with the `<podcast:transcript>` tag, hosted on `transcripts.captivate.fm`.
  - **228 episodes** (March 2022 to now) have **`.srt` caption files** and `.json` transcripts. I downloaded one and it has proper timestamped captions.
  - **362 episodes** in total have some transcript. The older ones are HTML pages only.
  - The rest (about 600 episodes) are **audio only** (MP3 in the feed).
- **Episode count:** **988 episodes** in the feed (May 2014 to Dec 2026), about **978 hours** of audio.
- **Cost to add:** The 228 SRT episodes are free to add. The HTML transcripts would need a little scraping.

## 2. Chat With Traders

- **Link:** https://chatwithtraders.com/ ([Apple Podcasts](https://podcasts.apple.com/us/podcast/chat-with-traders/id957265404))
- **RSS feed:** https://feeds.megaphone.fm/CWT9205947236
- **Why it's interesting to search:** Interviews with working traders, including discretionary day traders, prop traders, options traders, and quants. They talk about their actual setups, losing streaks, psychology, and how they got started. This is different from TTU's fund-manager focus, so together the two shows cover both retail/prop trading and institutional trading. Example questions: "What do traders say about recovering from a blown account?" or "Which guests trade order flow, and how do they describe it?"
- **Transcript source and format:** **Audio only.** The feed has no `<podcast:transcript>` tags, and the website doesn't publish transcripts. We would transcribe the MP3s from the feed with Whisper.
- **Episode count:** **341 episodes** (January 2015 to Nov 2026), about **386 hours** of audio.
- **Whisper cost:** At about 17× realtime (Dr. Fisher's number), 386 hours is about **23 hours** of transcription. To save time, we could start with a subset of around 150 episodes, or run it overnight.

---

### Other trading shows I checked

- **MacroVoices** (~300 episodes in feed): publishes PDF transcripts on macrovoices.com, but some need a free account.
- **Better System Trader** (242 episodes): audio only.
- **Flirting with Models** (128 episodes): only 9 HTML transcripts.
- **The Market Huddle** (300 episodes): audio only.
