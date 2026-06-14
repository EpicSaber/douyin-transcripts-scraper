[Douyin Transcripts Scraper](https://apify.com/apple_yang/douyin-transcripts-scraper?fpr=data)

# 📹 Douyin Transcripts Scraper API

A production-ready API for extracting spoken transcripts and structured metadata from Douyin videos.

---

## ✅ Overview

**Douyin Transcripts Scraper** helps you convert spoken Douyin video content into clean, usable text data — automatically.

Simply provide a Douyin video URL, and the API will extract:

- Speech transcripts (when available)
- Structured video metadata
- Creator information

Designed for developers, analysts, and data teams who need **stable, repeatable access to Douyin content**.

---

## 🎯 What You Can Get From This API

🎥 **Video data**

- Video URL
- Caption / description
- Favorite count, like count, share count,comment count
- Publish timestamp
- Music information

👤 **Creator data**

- Username
- Avatar
- Follower statistics

📝 **Transcript data**

- Full spoken text
- Optional VTT subtitle format

Fast, structured, and ready for automation — no manual work required.

---

## 💡 Typical Use Cases

- Extract spoken content from Douyin videos for research or NLP analysis
- Monitor trends, keywords, or narratives in short-form video content
- Build content analysis pipelines or internal data tools
- Archive and index video speech for search or compliance

---

## 🚀 How to Use

1. **Find a Video**

Locate the target video on Douyin 🔍
2. **Copy the URL**

Example: `https://v.douyin.com/E-rJvyKlmvs/`
3. **Run the Actor**

Paste the URL into the Douyin Transcripts Scraper and click **Start**
4. **Consume the Data**

View, copy, or download the extracted transcript and metadata 🎉

---

## ⚙️ Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `videoUrl` | string | ✅ | Douyin video URL |

---

## 📊 Output Example

The API returns structured JSON output, suitable for automation and downstream processing.

```
{
  "url": "https://www.douyin.com/video/7534679152504376595",
  "title": "雨天开车秒变“睁眼瞎”？玻璃起雾别慌！3步极速除雾法，新手必存#雨天开车除雾正确方法 #新手司机 #新手开车 #青年创作者成长计划 @抖音汽车",
  "videoUrl": "https://www.douyin.com/aweme/v1/play/?file_id=038848bc80a74afcb2b5e7d9d68763fb&is_play_url=1&line=0&sign=80ba1979680fbc76608581591adeec52&source=PackSourceEnum_AWEME_DETAIL&video_id=v0200fg10000d288r6vog65gb1sarnig",
  "audioUrl": "https://sf5-hl-cdn-tos.douyinstatic.com/obj/ies-music/7534679156710247206.mp3",
  "createTime": 1760845168,
  "playCount": 0,
  "commentCount": 163,
  "diggCount": 3478,
  "shareCount": 1490,
  "collectCount": 4286,
  "recommendCount": 90,
  "duration": 67.756,
  "text": "雨天开车玻璃上是不是很容易起雾...",
  "segments": [
    {
      "start": 0,
      "end": 2.82,
      "text": "雨天开车玻璃上是不是很容易起雾"
    },
    {
      "start": 2.82,
      "end": 4.18,
      "text": "你看我这个玻璃"
    },
    ...
  ],
  "errMsg": "",
  "nickname": "懂车小彬",
  "avatarUri": "https://p3-pc.douyinpic.com/aweme/100x100/aweme-avatar/tos-cn-avt-0015_d3d9c772518cb0a6b28375ad865ac23f.jpeg?from=327834062",
  "followerCount": 282841,
  "totalFavorited": 2461055,
  "timestamp": "2025-12-26T06:43:21.144Z"
}
```

## 🧠 Notes

- Transcript availability depends on the source video
- This Actor is actively maintained for long-term use
- Designed for predictable output and real-world data workflows
- Free users can only try video transcription with a duration of no more than **5 minutes**, while paid users are not limited by the duration.

---

## 📬 Support

If you have questions, feature requests, or encounter edge cases, feel free to reach out.

We aim to provide clear communication and fast technical support.