# Podcast Candidates for Lab 1 (rhit-wellsdm)

I looked at two podcasts about non-invasive neurotech and wearables. NeuroNoodle gets into how people read EEGs, and the HRV podcast gets into what we can learn from wearable heart data. I checked both RSS feeds on Dec. 4, 2026, counted the episodes and transcript links, and added up the listed runtimes.

## 1. NeuroNoodle Network Podcast

[Show website](https://neuronoodle.com/) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/neuronoodle-network-podcast-neurofeedback-wellness/id1579411008) · [RSS feed](https://anchor.fm/s/3d1f6660/podcast/rss)

- **Who’s on it.** Pete Jansons hosts, with Jay Gunkelman and Dr. Mari Swingle featured on the show.
- **Why I think it would be interesting to search.** They talk about EEG, brain mapping, and neurofeedback. Some episodes walk through real, de-identified EEG recordings. I’d be curious to see what patterns guests bring up when they talk about ADHD and what they look for in eyes-open vs. eyes-closed recordings. [Example episode](https://www.youtube.com/watch?v=h4mDbsRarBk)
- **What we’d have to process.** The RSS feed has **437 episodes** from October 2020 to November 2026, with about **297 hours of audio**. The feed has MP3s and no transcript links, so we’d use Whisper.
- **Whisper time.** Using Dr. Fisher’s estimate of 17× real time, the full feed would take about **17.5 hours** to transcribe. If we start with the newest 150 episodes (about 141 hours, since newer episodes run about 56 minutes each), that’s about **8.3 hours** at the same speed, so it fits in one overnight run.

## 2. Heart Rate Variability Podcast

[Castos show website](https://heart-rate-variability-podcast.castos.com/) · [Apple Podcasts](https://podcasts.apple.com/us/podcast/heart-rate-variability-podcast/id1525229424) · [RSS feed](https://feeds.castos.com/oon5)

- **Who’s on it.** Matt Bennett hosts, and Optimal HRV produces the show.
- **Why I think it would be interesting to search.** I’m interested in what wearables can actually tell us from heart rate variability (HRV). The show has interviews on HRV biofeedback, wearables in addiction recovery, and veteran resilience. The feed also has **65 “This Week in HRV” research roundups**. We could ask things like “What do guests say about how accurate wrist-based HRV is?” or “Which studies do they bring up when they talk about stress or recovery?” [Example episode](https://heart-rate-variability-podcast.castos.com/episodes/hrv-in-substance-use-recovery)
- **What we’d have to process.** The RSS feed has **106 episodes** from July 2025 to December 2026, with about **74 hours of audio**. All **105 timestamped `.vtt` files** linked in the feed downloaded successfully. The remaining episode has a text transcript on its episode page, so we can include all 106 without running Whisper. [Sample `.vtt` file](https://media-assets.castos.com/transcripts/2709477/transcript.vtt) · [Episode 26 text transcript](https://heart-rate-variability-podcast.castos.com/episodes/this-week-in-hrv-edition-episode-26)
- **Older episodes.** The show started in July 2020. Castos still has older episodes on its site. The 106 above are what’s in the current RSS feed. [First episode](https://heart-rate-variability-podcast.castos.com/episodes/what-is-heart-rate-variability)

## Note for the team

These would give us a third topic, brain and body sensing, alongside the AI and tech interviews and trading. Together they add **543 episodes** from the two feeds. HRV would be the easier one to add since the transcripts are already there. If we also need Whisper for How I Built This or Chat With Traders, I’d start with a smaller batch of NeuroNoodle episodes and see how long it takes.

