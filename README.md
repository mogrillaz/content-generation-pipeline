# Content Generation Pipeline: Automated Video Production

Fully automated video content creation system. Story generation → content description → video production → publishing. **Output: 2+ videos per week, zero manual production work.**

## 🎯 The Problem

Manual content creation is slow:
- Write story/script: 30–60 min
- Create SEO description: 15 min
- Produce video (editing, effects): 2–4 hours
- Upload, optimize, schedule: 30 min
- **Total: 4–5 hours per video**
- **Per week (2 videos): 8–10 hours**

## ✅ The Solution

Fully automated pipeline:
1. **Story Generation** (Llama via OpenRouter) – 30 seconds
2. **SEO Metadata** (Haiku via OpenRouter) – 10 seconds
3. **Video Production** (Veo3 AI video gen) – 2–3 minutes
4. **Publishing** (Blotato – hosted distribution) – 10 seconds
5. **Analytics** (track performance, iterate)

**Result: 2+ videos per week, production time: ~5 minutes total (for 2 videos)**

## 📊 Impact

| Metric | Before | After | Impact |
|--------|--------|-------|--------|
| **Time per video** | 2–3 hours | ~2 min | **98% faster** |
| **Weekly output** | 2 videos | 2+ videos | Consistent |
| **Cost per video** | €10–20 (tools) | €0.50 (LLM API) | **95% cheaper** |
| **Iteration speed** | 1 week | Daily | A/B test fast |

## 🏗 Architecture

```
Trigger (Daily or Manual)
    ↓
Story Generation Pipeline
    ├─ Llama 3 (via OpenRouter) – Low-cost, creative
    ├─ Prompt: "Generate a short, engaging story for social media"
    ├─ Output: 50–100 word narrative
    ↓
Metadata & Description Generation
    ├─ Haiku (via OpenRouter) – Fast, cheap
    ├─ Prompt: "SEO description for this story (hashtags, keywords)"
    ├─ Output: Description + hashtags + call-to-action
    ↓
Video Generation
    ├─ Veo3 AI (text-to-video)
    ├─ Input: Story
    ├─ Parameters: Duration (15–60s), style, aspect ratio
    ├─ Output: Video file (MP4)
    ↓
Asset Management & Publishing
    ├─ Blotato (video hosting + distribution)
    ├─ Uploads video automatically
    ├─ Applies metadata (title, description, tags)
    ├─ Schedules publishing (optional)
    ├─ Syncs to: TikTok, Instagram Reels, YouTube Shorts
    ↓
Analytics & Feedback Loop
    ├─ Track views, engagement, CTR
    ├─ Store performance metrics in database
    ├─ Iterate: what story types perform best?
```

## 🔧 Tech Stack

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Story Generation** | Llama 3 (OpenRouter) | Creative, cost-effective (~$0.001 per story) |
| **Metadata** | Haiku (OpenRouter) | Fast SEO optimization (~$0.0001 per description) |
| **Video Production** | Veo3 | Text-to-video, photorealistic output |
| **Distribution** | Blotato | Centralized video hosting + multi-platform publishing |
| **Orchestration** | n8n or custom Python | Workflow automation, scheduling |
| **Monitoring** | Google Sheets / Analytics | Performance tracking, optimization |

## 🎬 How It Works (End-to-End)

### **1. Story Generation**

```
Trigger: Daily at 9:00 AM

Llama Prompt:
"Generate a short, engaging story for social media (TikTok/Instagram Reels).
Style: Inspirational, surprising, or entertaining.
Length: 50–100 words.
Include: Setup, twist, payoff.
Make it relatable."

Output:
"Sarah had been unemployed for 6 months. 
She decided to learn coding instead of applying to jobs.
6 months later, she landed her dream role.
The difference? She built 3 projects instead of 300 applications."
```

### **2. Metadata & SEO**

```
Haiku Prompt:
"Create an SEO description and hashtags for this story:
[insert story]

Return format:
Description: [2–3 sentences, keyword-rich]
Hashtags: [8–10 relevant tags]
CTA: [Call-to-action for engagement]"

Output:
Description: "Career change doesn't require the perfect degree. 
Sarah learned to code and landed her dream job in 6 months. 
Your path is yours to build. ✨"

Hashtags: #CareerChange #CodingJourney #Inspiration #TechJobs #SelfImprovement #PersonalGrowth #DreamJob #NewSkills

CTA: "Have you made a career change? Share your story below 👇"
```

### **3. Video Generation**

```
Veo3 Request:
{
  "prompt": "Sarah had been unemployed for 6 months. 
She decided to learn coding instead of applying to jobs.
6 months later, she landed her dream role.",
  "duration_seconds": 30,
  "style": "cinematic, inspiring",
  "aspect_ratio": "9:16" (for mobile),
  "quality": "high"
}

Output: video_20250507_001.mp4 (30 seconds, 1080×1920)
```

### **4. Publishing**

```
Blotato Upload:
{
  "file": "video_20250507_001.mp4",
  "title": "Career Change: From Unemployment to Dream Job",
  "description": "[metadata from step 2]",
  "hashtags": "[from step 2]",
  "platforms": ["tiktok", "instagram_reels", "youtube_shorts"],
  "schedule": "2025-05-07 18:00 UTC",
  "thumbnail": "[auto-generated from first frame]"
}

Result:
✅ Posted to TikTok
✅ Posted to Instagram Reels
✅ Posted to YouTube Shorts
✅ Analytics tracking live
```

## 🎓 Design Decisions

### **Why Llama + Haiku, not GPT-4?**
- **Cost:** Llama is 10–20× cheaper than GPT-4
- **Speed:** Haiku is 50× faster than GPT-4, still high quality
- **Trade-off:** 5–10% less creativity, but **doesn't matter** for social media
- **Economics:** Llama costs $0.001 per story, GPT-4 costs $0.02 — at 2 videos/week, that's $0.10/week vs. $0.40/week — scales to 100×/week easily

### **Why Veo3 for video?**
- **Quality:** Photorealistic, not cartoonish like some competitors
- **Speed:** ~2 minutes per 30-second video
- **Cost:** ~$0.50 per video (much cheaper than paying human editor)
- **Consistency:** Same quality every time (no human variance)

### **Why Blotato?**
- **Multi-platform:** One upload → TikTok, Instagram, YouTube, etc.
- **Distribution:** Handles scheduling, optimal posting times
- **Analytics:** Central dashboard for all platform performance
- **No manual re-uploads:** Never copy/paste between apps again

### **Why orchestrate in n8n?**
- **Visual workflow:** Easy to see & debug the pipeline
- **Scheduling:** Cron-based automation, no backend needed
- **Error handling:** If Veo3 fails, retry + alert
- **Monitoring:** Log every step, know where pipeline breaks

## 🔄 Daily Workflow

```
09:00 AM → Story auto-generates (Llama)
09:01 AM → Metadata auto-generates (Haiku)
09:02 AM → Veo3 produces video (~2 min)
09:04 AM → Blotato uploads to all platforms
09:05 AM → n8n logs success to database
06:00 PM → Video goes live (scheduled post)
24h later → Analytics collected, performance tracked
```

## 📈 Metrics & Optimization

**What we track:**
- Views per video
- Watch time
- Engagement rate (likes, comments, shares)
- CTR (click-through on CTA)
- Follower growth

**What we optimize:**
- Story topic (which themes perform best?)
- Video length (15s vs. 30s vs. 60s?)
- Posting time (when does audience engage most?)
- Hashtag strategy (which combinations work?)
- CTA phrasing (what drives clicks?)

**Feedback loop:**
- Weekly analysis: top 3 stories, flop stories
- Adjust Llama prompt based on winners
- A/B test different video lengths
- Iterate continuously

## 🚀 Capabilities & Variations

**What this pipeline can do:**
- Generate stories in different styles (inspirational, funny, educational, shocking)
- Produce videos for different platforms (TikTok, Instagram, YouTube, LinkedIn)
- Support multiple languages (adapt Llama/Haiku prompts)
- A/B test variations (generate 3 versions of a story, compare performance)
- Integrate with trending topics (fetch trending hashtags, auto-generate relevant content)

**Example variations:**
```
Type: "Educational" → Stories about learning & skills
Type: "Motivational" → Life-changing moments & comebacks
Type: "Trending" → Relevant to current events (data-driven)
Type: "Data-driven" → Stats + visualization stories
```

## 🔐 Quality Control

**What prevents low-quality output:**
1. **Prompt engineering:** Stories go through 3 refinement rounds if quality is low
2. **Human review (optional):** Can add manual approval before publishing (slower, but higher quality)
3. **A/B testing:** Auto-disable bad performers (if video gets <100 views in 24h, pause similar topics)
4. **Monitoring:** Track flop rate; if >20% flops, pause generation & debug

## 📊 Cost Breakdown (Weekly)

| Component | Cost | Notes |
|-----------|------|-------|
| **Llama (2 stories)** | $0.002 | 2 stories × $0.001 each |
| **Haiku (2 descriptions)** | $0.0002 | 2 descriptions × $0.0001 each |
| **Veo3 (2 videos)** | ~$1.00 | 2 videos × ~$0.50 each |
| **Blotato (hosting)** | ~$0 | Included in plan or minimal |
| **Total per week** | ~$1.00 | |
| **Total per month** | ~$4.00 | |

**Compare:** Manual production = 10 hours/week × €25/hour = €250/week

**Savings: 98%**

## 🎓 Lessons Learned

- **Model routing matters:** Use cheap models for commodity tasks (story gen), better models for quality-critical tasks (not applicable here)
- **Veo3 quality:** First versions are rough, but improve dramatically after 2–3 iterations on prompt
- **Consistency over perfection:** 2 mediocre videos/week beats 1 perfect video/month
- **Feedback loops:** Tracking metrics is 50% of success — you can't optimize blind
- **Multi-platform distribution:** One video, multiple platforms = 3–5× reach

## 🚀 Future Roadmap

- [ ] Add voice-over generation (text-to-speech in multiple languages)
- [ ] Integrate with trending topic APIs (auto-generate timely content)
- [ ] Build recommendation engine (predict which stories will perform best)
- [ ] Add user-generated content integration (remix user stories into videos)
- [ ] Expand to long-form content (YouTube videos, not just Shorts)

---

**This pipeline generates 100+ videos per year with < 1 hour of total production time.**
