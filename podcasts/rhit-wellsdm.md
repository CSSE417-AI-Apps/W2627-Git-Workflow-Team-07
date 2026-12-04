# Podcast Candidates for Lab 1 (rhit-wellsdm)

Theme: **non-invasive neurotech and wearables.** One show is audio only, so we'd transcribe it with Whisper. The other publishes `.vtt` caption files for almost every episode.

Checked on 2026-12-03 by downloading each show's RSS feed (counting `<item>` tags, adding up `<itunes:duration>`, and counting `<podcast:transcript>` tags) and downloading a sample transcript.

---

## 1. NeuroNoodle Network Podcast

- **Link:** https://neuronoodle.com/ ([Apple Podcasts](https://podcasts.apple.com/us/podcast/neuronoodle-network-podcast-neurofeedback-wellness/id1579411008))
- **RSS feed:** https://anchor.fm/s/3d1f6660/podcast/rss
- **Hosts:** Pete Jansons, with co-hosts Jay Gunkelman (a qEEG expert who has read hundreds of thousands of brain scans) and Dr. Mari Swingle
- **Why it's interesting to search:** It's about non-invasive brain tech: EEG, qEEG brain mapping, and neurofeedback. In many episodes Jay Gunkelman reads a real, de-identified EEG on air and explains what he sees, like "alpha stuck open" or signs of concussion. The same conditions (ADHD, anxiety, concussion, sleep, autism) come up across hundreds of episodes, which supports questions like "What EEG patterns do the guests link to ADHD?" or "What do they say about eyes-open vs. eyes-closed recordings?"
- **Transcript source and format:** **Audio only.** The feed has no `<podcast:transcript>` tags, so we'd transcribe the MP3s from the feed with Whisper.
- **Episode count:** **437 episodes** (October 2020 to November 2026), about **297 hours** of audio (about 41 minutes per episode).
- **Whisper cost:** At about 17× realtime (Dr. Fisher's number), 297 hours is about **17.5 hours** of transcription. We could run it over two nights, or start with a subset of about 150 episodes.
- **Note:** The show is run by a neurofeedback practice, so some episodes are promotional. Most are educational interviews and EEG readings.

## 2. Heart Rate Variability Podcast

- **Link:** https://heartratevarabilitypodcast.com (the site's domain really is spelled "varability") ([Apple Podcasts](https://podcasts.apple.com/us/podcast/heart-rate-variability-podcast/id1525229424))
- **RSS feed:** https://feeds.castos.com/oon5
- **Host:** Matt Bennett. Presented by Optimal HRV.
- **Why it's interesting to search:** HRV is one of the main signals that wearables (chest straps, rings and watches) measure. The show covers the research behind it and how wearables use it, not one company's device. It mixes guest interviews (HRV biofeedback, using wearables to track mental health and relapse risk, veteran resilience) with a weekly "This Week in HRV" research roundup. That supports questions like "What do guests say about how accurate wrist-based HRV is?" or "Which studies link HRV to stress or recovery?"
- **Transcript source and format:** **`.vtt` caption files for 105 of 106 episodes**, linked in the RSS feed with `<podcast:transcript>` tags (hosted on `media-assets.castos.com`). I downloaded one and it has timestamped captions with speaker labels.
- **Episode count:** **106 episodes** in the feed (July 2025 to December 2026), about **74 hours** of audio. About 20 of them are the shorter weekly news episodes.
- **Cost to add:** Free. No Whisper time needed.
- **Note:** The show is newer and smaller than our other picks. Its Apple Podcasts ID suggests it started around 2020, so there may be older episodes that are no longer in the feed.

---

### Note for the team

Together these add a third topic (brain and body sensing) next to AI/tech interviews and trading. They also add about 540 episodes. NeuroNoodle is another audio-only show, so if we pick it along with How I Built This or Chat With Traders, we should budget Whisper time carefully. The HRV podcast costs nothing to add.
