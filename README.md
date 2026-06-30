[Instagram Post Video Reels Video   Audio Downloader Multiple](https://apify.com/alpha-scraper/instagram-post-video-reels-video---audio-downloader-multiple?fpr=data)

---

# 🚀 Instagram Post & Reels Video Audio Downloader (Multiple URLs)

**🔥 Extract high-quality **audio URLs from Instagram Reels & Post Videos** in bulk — fast, clean, and reliable.**

---

## 📌 Overview

The **Instagram Post & Reels Video Audio Downloader** is a powerful Apify actor designed to extract **audio links and metadata** from Instagram video content.

Whether you're working with:

- 🎬 Instagram Reels
- 📹 Instagram Post Videos

This actor allows you to **process multiple URLs at once** and get structured, ready-to-use data.

---

## 🎯 Key Features

- ✨ Bulk URL processing
- 🎧 Extract direct **downloadable audio URLs**
- 📊 Clean and structured output
- ⚡ Fast and efficient execution
- 🔁 Retry-friendly (ensures maximum data success)
- 📦 Rich metadata for each audio format
- 🧠 Smart formatting (likes, comments, dates)

---

## 📥 What Data This Actor Provides

This actor extracts the following data from each Instagram video:

- 🔗 Original post/reel URL
- 👤 Author username
- 📝 Caption/description
- ❤️ Likes count
- 💬 Comments count
- 🖼 Thumbnail image
- 📅 Upload date
- ⏱ Duration of the video
- 🎵 Audio format details (multiple formats)

---

## 📤 Output Structure

Each processed URL returns a JSON object like this:

```
{
  "original_url": "https://www.instagram.com/reel/xxxxx/",
  "author_username": "username",
  "description": "Sample caption text",
  "likes": "12.3K",
  "comments": "1.2K",
  "thumbnail": "https://image-url.jpg",
  "upload_date": "June 5, 2025",
  "duration": 12.13,
  "audio_formats_metadata": [
    {
      "url": "https://audio-----------------------------------------------url.mp3",
      "format_id": "140",
      "ext": "m4a",
      "acodec": "aac",
      "format_note": "medium",
      "metadata": {
        "streams": [...],
        "format": {...}
      }
    }
  ]
}
```

---

## 🧾 Field Explanation

| Field | Description |
| --- | --- |
| 🔗 `original_url` | Clean Instagram video URL |
| 👤 `author_username` | Creator username (without @) |
| 📝 `description` | Caption text of the post |
| ❤️ `likes` | Total likes (formatted: K/M) |
| 💬 `comments` | Total comments (formatted: K/M) |
| 🖼 `thumbnail` | Video thumbnail image |
| 📅 `upload_date` | Human-readable upload date |
| ⏱ `duration` | Video duration (seconds) |
| 🎵 `audio_formats_metadata` | List of available audio formats |

---

## 🎧 Audio Format Details

Each audio format includes:

- 🔗 Direct audio URL
- 🎼 Codec type
- 📦 File format (mp3/m4a etc.)
- 🧾 Bitrate & quality info
- 📊 Deep metadata (streams + format info)

---

## 🧠 Benefits & Advantages

- ✅ Extract **downloadable audio instantly**
- ✅ Works with **multiple Instagram URLs at once**
- ✅ Perfect for:
- Content creators 🎬
- Developers 👨‍💻
- Data analysts 📊
- Automation workflows 🤖
- ✅ No manual effort required
- ✅ Clean and ready-to-use JSON output

---

## ⚙️ Input Example

Provide one or more Instagram URLs:

```
{
    "startUrls": [
        {
            "url": "https://www.instagram.com/p/DQw7ZjRCHnV/"
        },
        {
            "url": "https://www.instagram.com/reels/DVRTh5zj6tx/"
        },
        {
            "url": "https://www.instagram.com/reel/DQJ-vbJkbvX/?utm_source=ig_web_button_share_sheet"
        },
        {
            "url": "https://www.instagram.com/reel/DV3aqewE1j6/?utm_source=ig_web_copy_link&igsh=NTc4MTIwNjQ2YQ=="
        },
        {
            "url": "https://www.instagram.com/reel/DI4WihvBwKC/?utm_source=ig_web_copy_link"
        }
    ]
}
```

---

## 📤 Output Example

```
[
  {
    "original_url": "https://www.instagram.com/p/DQw7ZjRCHnV/",
    "author_username": "1421738679",
    "description": "Unleash your inner champion.\nThe new CR7 Energy captures an unstoppable spirit in every spray.\nAre you ready to feel the Energy?\n\n#CR7Fragances #CR7Energy",
    "likes": "1.5M",
    "comments": "16.6K",
    "thumbnail": "https://instagram.fsof8-1.fna.fbcdn.net/v/t51.82787-15/573794259_18542414452042680_5503810216838186032_n.jpg?stp=dst-jpg_e15_fr_p1080x1080_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi4xMDgweDE5MjAuc2RyLmY4Mjc4Ny5kZWZhdWx0X2NvdmVyX2ZyYW1lLmMyIn0&_nc_ht=instagram.fsof8-1.fna.fbcdn.net&_nc_cat=100&_nc_oc=Q6cZ2gGI7g34ckKLhTx_j1L_V0ZuRF1j-y0axY89OHw-Of0hgdmK_nAWsm2LG5-wf9YzEzE&_nc_ohc=Syg6Rkj4WxUQ7kNvwGRAEgh&_nc_gid=owKrIrx5MvxcOrVDh0q16g&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfykyUQkZMjlj5NWy0Y-Bo8hFitU4P5a1GEN_cQVAUypFQ&oe=69C1DBE4&_nc_sid=d885a2",
    "upload_date": "November 7, 2025",
    "duration": 20,
    "audio_formats_metadata": [
      {
        "url": "https://instagram.fsof8-1.fna.fbcdn.net/o1/v/t2/f2/m86/AQORXGQ9lqfy65gFH79qH-qCk3bt93ECeURn47HhiQaOnCpdgINd3dea69_r-wWvac4I6ekiEtonZumoEbUeKmfe.mp4?_nc_cat=104&_nc_oc=Adp8D5Q2ccbgEQgIqZbb2qmMFaafMplmW7pRNFuxbwmQQ7-vo_wrzCi-esPqEIqZbfk&_nc_sid=9ca052&_nc_ht=instagram.fsof8-1.fna.fbcdn.net&_nc_ohc=h3BrBvtgZv8Q7kNvwHBG3cS&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMyLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjo0MjA2NTQxNDIyOTE5ODU1LCJhc3NldF9hZ2VfZGF5cyI6MTMxLCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MjAsImJpdHJhdGUiOjQxNjc5LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=owKrIrx5MvxcOrVDh0q16g&_nc_ss=8&_nc_zt=28&oh=00_AfynmTbFaOhzm5PeBhDLHGGKf_IcWhEfxQVjPXsDPJOOCA&oe=69BDF962",
        "format_id": "dash-1910297036590224a",
        "ext": "m4a",
        "acodec": "mp4a.40.5",
        "format_note": "DASH audio",
        "metadata": {}
      }
    ]
  },
  {
    "original_url": "https://www.instagram.com/reels/DVRTh5zj6tx/",
    "author_username": "59069766494",
    "description": "“Fix this today.” . . #pushups #reels #gymvideos #workoutknowledge #formcorrection",
    "likes": "36.1K",
    "comments": "25",
    "thumbnail": "https://instagram.fvag1-1.fna.fbcdn.net/v/t51.82787-15/641222544_17974704923974495_3052610969419924370_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi41NDB4OTYwLnNkci5mODI3ODcuZGVmYXVsdF9jb3Zlcl9mcmFtZS5jMiJ9&_nc_ht=instagram.fvag1-1.fna.fbcdn.net&_nc_cat=107&_nc_oc=Q6cZ2gGeV3MgBXUDc1pTuE1FMC2VrW-SLs2AyawkOodWJH0WiHU1Xh-ogWwiVY2w_qUF03s&_nc_ohc=d83tuYq6hMQQ7kNvwHwCF9f&_nc_gid=v6U3QXf6eRufgJX5KgtLOA&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfxJDgg7JI8Em4Vyd1I7_INU3f8L0nB3PgxfFRfffvBEJw&oe=69C1E85F&_nc_sid=d885a2",
    "upload_date": "February 27, 2026",
    "duration": 17.229,
    "audio_formats_metadata": [
      {
        "url": "https://instagram.fdiq2-1.fna.fbcdn.net/o1/v/t2/f2/m78/AQNcRD4vTp7a3vArc69SoMb6ktpQqHEnIKwhWzpDGRiYbwSojMVSxLCTZ910NvwEi2u-FChejVgn2mjnV3BUBnOZoXDTiiXV_8lDdco.mp4?_nc_cat=111&_nc_oc=AdoFIuANOrQMfzW4Ih0idPvrnbMhDNFeHA9XHxSedVzBzA2oZqD8jefTtpxFQc9zX5E&_nc_sid=9ca052&_nc_ht=instagram.fdiq2-1.fna.fbcdn.net&_nc_ohc=H73Wp4DK4poQ7kNvwHYdL76&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjoxNzg4MzA1MjgwMDQ2MjM3MywiYXNzZXRfYWdlX2RheXMiOjE5LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MTcsImJpdHJhdGUiOjY5MDg2LCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=v6U3QXf6eRufgJX5KgtLOA&_nc_ss=8&_nc_zt=28&oh=00_AfzR7fRFcdso0iAGxjBJb2P_ihUhZ7NN5vzNEvGcb7EY8g&oe=69BDED38",
        "format_id": "dash-3872799556357071a",
        "ext": "m4a",
        "acodec": "mp4a.40.5",
        "format_note": "DASH audio",
        "metadata": {}
      }
    ]
  },
  {
    "original_url": "https://www.instagram.com/reel/DQJ-vbJkbvX/?utm_source=ig_web_button_share_sheet",
    "author_username": "6937659083",
    "description": "HE’S HOME.",
    "likes": "1.8M",
    "comments": "63.7K",
    "thumbnail": "https://instagram.fjed4-3.fna.fbcdn.net/v/t51.71878-15/571188833_1593618104956653_2715622681473472655_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi42NDB4MTEzNi5zZHIuZjcxODc4Lm5mcmFtZV9jb3Zlcl9mcmFtZS5jMiJ9&_nc_ht=instagram.fjed4-3.fna.fbcdn.net&_nc_cat=1&_nc_oc=Q6cZ2gGSQivmpZEN5L9tDR0PwZtkIsNvrz2oMQoXIZUBOREI7JnBu3ljTgOKJMUWT06e5Bw&_nc_ohc=P0VTZTrkVmYQ7kNvwHSfoAL&_nc_gid=E4o7t2bncYZfV_7jemTrJQ&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfywFsIkpx6DBxvzor6U0YT6RF51aetqJ_7QtwjnMs_2Lg&oe=69C1D4CE&_nc_sid=d885a2",
    "upload_date": "October 23, 2025",
    "duration": 64.189,
    "audio_formats_metadata": [
      {
        "url": "https://instagram.fjed4-3.fna.fbcdn.net/o1/v/t2/f2/m86/AQMEhj2GamZQwmf8_MEGuwXkq8r2GY6-fnXmYkk6QGg2oJA9EuDprSuWfU5chzoUAU_0haQ6FrAGCJic_mrWjC0.mp4?_nc_cat=105&_nc_oc=Adp4r6F1JdFahszNkupo8GvPbS3YdyVsFR6xf-lJY8r4XaWpzX2PHZvLSC1xzow7EQg&_nc_sid=9ca052&_nc_ht=instagram.fjed4-3.fna.fbcdn.net&_nc_ohc=8ohFm15H7WcQ7kNvwFTEFzj&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjozMTgzNjE5OTQ1MTM2ODc2LCJhc3NldF9hZ2VfZGF5cyI6MTQ3LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6NjQsImJpdHJhdGUiOjcwODAyLCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=E4o7t2bncYZfV_7jemTrJQ&_nc_ss=8&_nc_zt=28&oh=00_AfxZLqBHW7bzx34qCvqdlfR-dfQe5lRL1KHUQJbhyJQFGQ&oe=69BDEDA3",
        "format_id": "dash-795960779950387a",
        "ext": "m4a",
        "acodec": "mp4a.40.5",
        "format_note": "DASH audio",
        "metadata": {}
      }
    ]
  },
  {
    "original_url": "https://www.instagram.com/reel/DV3aqewE1j6/?utm_source=ig_web_copy_link&igsh=NTc4MTIwNjQ2YQ==",
    "author_username": "5957738383",
    "description": "“Train hard.Eat clean.Stay Focused.”\n\n#weightgain #weightless #gym #viralreels #virals",
    "likes": "161.1K",
    "comments": "160",
    "thumbnail": "https://scontent-gig4-2.cdninstagram.com/v/t51.82787-15/650270852_18400934677194384_5243903925620246859_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi43MjB4MTI4MC5zZHIuZjgyNzg3LmRlZmF1bHRfY292ZXJfZnJhbWUuYzEifQ&_nc_ht=scontent-gig4-2.cdninstagram.com&_nc_cat=1&_nc_oc=Q6cZ2gGTwh1I2GPmH_iP6_ouvyAZt1ymyS020fuUvwnQHxlFc6l7jHSprv9A-nJQab_0EXE&_nc_ohc=jnKQxYHjNGAQ7kNvwFJR0jJ&_nc_gid=53kHfla4TNyQMRVVh5rU0Q&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_AfxD2XFnAdPkLdUOzZzdgDMgWC74JbglIG3esXbsbN7IHg&oe=69C1FC05&_nc_sid=d885a2",
    "upload_date": "March 14, 2026",
    "duration": 13.133,
    "audio_formats_metadata": [
      {
        "url": "https://scontent-gig4-1.cdninstagram.com/o1/v/t2/f2/m78/AQPQn4xNGfXAy1uteQXoe2sdZ1YxGkNRVxehTJIfU85jCz8p9qvoj0Ji3RhtmQs5wvS06Ga_9qf4S5Zkp4uySWjwqcKA3mifR4OHihk.mp4?_nc_cat=105&_nc_sid=9ca052&_nc_ht=scontent-gig4-1.cdninstagram.com&_nc_ohc=dFjnke3hhWkQ7kNvwE0exEZ&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMxLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjoxNzg3ODQ0MTU3MjUyMDk0OCwiYXNzZXRfYWdlX2RheXMiOjUsInZpX3VzZWNhc2VfaWQiOjEwMDk5LCJkdXJhdGlvbl9zIjoxMywiYml0cmF0ZSI6NjMxODcsInVybGdlbl9zb3VyY2UiOiJ3d3cifQ%3D%3D&ccb=17-1&_nc_gid=53kHfla4TNyQMRVVh5rU0Q&_nc_ss=8&_nc_zt=28&oh=00_AfyaovV4Pv1tGvqu0eSeYMXx32xPnCkrzI4F057IPuNZ7Q&oe=69BE0006",
        "format_id": "dash-2785025231848061a",
        "ext": "m4a",
        "acodec": "mp4a.40.5",
        "format_note": "DASH audio",
        "metadata": {}
      }
    ]
  },
  {
    "original_url": "https://www.instagram.com/reel/DI4WihvBwKC/?utm_source=ig_web_copy_link",
    "author_username": "1311592681",
    "description": "tiny toggles, BIG changes. Select Details capability in the Object Selection Tool is here to flex the fine print. Link in bio to try it now 🔍🎨",
    "likes": "883",
    "comments": "10",
    "thumbnail": "https://scontent-ord5-2.cdninstagram.com/v/t51.71878-15/503321698_1383023316240388_6900321248695387366_n.jpg?stp=dst-jpg_e15_tt6&efg=eyJ2ZW5jb2RlX3RhZyI6ImltYWdlX3VybGdlbi42MTJ4NzY1LnNkci5mNzE4NzguZGVmYXVsdF9jb3Zlcl9mcmFtZS5jMiJ9&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_cat=104&_nc_oc=Q6cZ2gHllXMs4m2hfS7_V1lnIGZ2Wi7VUKI-i90mIx8W54B8U3FR2enNpYwPoyhP22FjLbE&_nc_ohc=QjJp5PR5_t8Q7kNvwEgztXS&_nc_gid=o7P0TXHBCNYQK75lgzgaTg&edm=ANTKIIoBAAAA&ccb=7-5&oh=00_Afyf4DNrdFpPNcixsAlzvCBPADWwY0NPM1jh3Jd1OAPdTQ&oe=69C1D0E4&_nc_sid=d885a2",
    "upload_date": "April 25, 2025",
    "duration": 20.166,
    "audio_formats_metadata": [
      {
        "url": "https://scontent-ord5-2.cdninstagram.com/o1/v/t2/f2/m86/AQMs5YqOnJj2wUS4mQz7SkglvzzcN6KrJvlHCkubYxsX0d6CBIpxuKyWk3XG58PQC2BOXnGHw2iqPuwbm7zDvlA.mp4?_nc_cat=104&_nc_sid=9ca052&_nc_ht=scontent-ord5-2.cdninstagram.com&_nc_ohc=Fh1ae8u_j28Q7kNvwHKexeX&efg=eyJ2ZW5jb2RlX3RhZyI6ImlnLXhwdmRzLmNsaXBzLmMyLUMzLmRhc2hfbG5faGVhYWNfdmJyM19hdWRpbyIsInZpZGVvX2lkIjpudWxsLCJvaWxfdXJsZ2VuX2FwcF9pZCI6OTM2NjE5NzQzMzkyNDU5LCJjbGllbnRfbmFtZSI6ImlnIiwieHB2X2Fzc2V0X2lkIjoxMzU2MzI1MTE1NTc2ODc1LCJhc3NldF9hZ2VfZGF5cyI6MzI3LCJ2aV91c2VjYXNlX2lkIjoxMDA5OSwiZHVyYXRpb25fcyI6MjAsImJpdHJhdGUiOjY3MjcwLCJ1cmxnZW5fc291cmNlIjoid3d3In0%3D&ccb=17-1&_nc_gid=o7P0TXHBCNYQK75lgzgaTg&_nc_ss=8&_nc_zt=28&oh=00_Afz_PsicBPItUaIzMZ94mUaJqr_UkQSmRlxeA-VmfVzChQ&oe=69BDFD88",
        "format_id": "dash-665045486380932a",
        "ext": "m4a",
        "acodec": "mp4a.40.5",
        "format_note": "DASH audio",
        "metadata": {}
      }
    ]
  }
]
```

---

## 🛠 Best Practices

- 💡 Use valid Instagram URLs only
- 💡 Provide multiple URLs to maximize efficiency
- 💡 If some data is missing → **rerun the actor**
- 💡 Avoid duplicate URLs
- 💡 Ensure URLs are public and accessible

---

## ⚠️ Common Errors & How to Avoid Them

### ❌ Invalid URL

👉 Make sure the link is a valid Instagram post or reel

---

### ❌ Private Content

👉 Private or restricted posts may not return data

---

### ❌ Temporary Failures

👉 Simply rerun the actor — it usually resolves the issue

---

### ❌ Missing Data Fields

👉 Some posts may not contain all metadata

---

### ❌ Rate Limits

👉 Running too many requests quickly may cause temporary issues

✔ Solution: Retry after a short time

---

## 🔁 Retry Strategy

- If any URL fails:

👉 Just rerun the actor

👉 It is designed to **recover and fetch missing results**

---

## 🧩 Use Cases

- 🎧 Audio extraction for reels
- 📊 Instagram data analysis
- 📥 Media downloading tools
- 🤖 Automation pipelines
- 📱 Social media tools

---

## 🔍  Keywords (for Apify Ranking)

- Instagram audio downloader
- Instagram reels audio extractor
- Instagram video audio download API
- Extract audio from Instagram reels
- Bulk Instagram downloader
- Instagram reels scraper
- Instagram media extractor
- Download Instagram audio URL
- Instagram reels API

---

## 🏁 Final Notes

✨ This actor is optimized for:

- Speed ⚡
- Accuracy 🎯
- Bulk processing 📦

💯 Perfect for anyone who needs **reliable Instagram audio extraction at scale**

---

# Here my another actors:

## Youtube Iteams:

- [🎶 Youtube Audio Downloader (Video/Shorts)](https://console.apify.com/actors/lTUPL4gmLTDNXBeWw/source)
- [Youtube Video Downloader Advanced](https://console.apify.com/actors/XOpQsUkgGZLGSCJd0/source)
- [Youtube Video Downloader ( Soundless )](https://console.apify.com/actors/gFsczW1QplIquv9eL/source)
- [Youtube Video Downloader](https://console.apify.com/actors/9kZQcUlHZRKp1ilZA/source)
- [Youtube Video Details Scraper](https://console.apify.com/actors/On4VfiWjGnT79clm1/source)
- [Youtube Transcript Ninja (Subtitles)](https://console.apify.com/actors/eWrsJHhdeEbVHChpX/source)
- [Youtube Thumbnails Downloader & Scraper](https://console.apify.com/actors/YShot3wkL0HJdRkD0/source)
- [Youtube Tags or Hashtags Scraper](https://console.apify.com/actors/O1FU99ID2ccR5wcS8/source)
- [Youtube Tags Scraper](https://console.apify.com/actors/1wVokAhQLbbeeFVfR/source)
- [Youtube Shorts Scraper lite](https://console.apify.com/actors/bOyWDt1IbXZsadWRp/source)
- [Youtube Shorts Downloader Pro](https://console.apify.com/actors/bN1AjNRMops81rGkg/source)
- [Youtube Shorts Comments Scraper](https://console.apify.com/actors/ON1C4qgHaEQEhhEmI/source)
- [Youtube Community Posts Scraper](https://console.apify.com/actors/X38E51BParHFNaCw1/source)
- [Youtube Channel Id Scraper Pro](https://console.apify.com/actors/2uuIEovgGHcYjEKyN/source)
- [Youtube Video Transcript  Scraper ( Subtitles )](https://console.apify.com/actors/IEmSN6FkNn0tw10BA/source)
- [Youtube Video Comments Scraper](https://console.apify.com/actors/URh4zBT1aesfE8QKc/source)
- [Youtube Shorts Scraper  Pro](https://console.apify.com/actors/G4McyHJJzc2TbUSo6/source)
- [Youtube Shorts Scraper](https://console.apify.com/actors/XP0WgKweF1M83FnmR/source)
- [Youtube Channel Scraper](https://console.apify.com/actors/ufMZfwMgyHeaoDdAd/source)
- [YouTube Video Description Extractor](https://console.apify.com/actors/Xqae3CmxqT3HfHaJ5/source)
- [YouTube Hashtag Scraper](https://console.apify.com/actors/d4bYqQ0LWuczEgumx/source)
- [YouTube Description Scraper pro](https://console.apify.com/actors/OVymx0bku0C8gowB0/source)
- [YouTube Comments Scraper | Pay Per Result](https://console.apify.com/actors/ict6AecoJ85T4RthZ/source)
- [YouTube Channel ID Scraper](https://console.apify.com/actors/P9XlG8ylMGqfoelOg/source)

## Tiktok Iteams:

- [Tiktok Video Downloader](https://console.apify.com/actors/dlyQGIrqOracdqOeb/source)
- [Tiktok Video Details Scraper Pro](https://console.apify.com/actors/kZMMAHBehLOdG2FBb/source)
- [Tiktok Profile Scraper](https://console.apify.com/actors/C9mdCvPs7mDV8AYdd/source)
- [TikTok Video Scraper](https://console.apify.com/actors/7NjipRJbS73X9Io90/source)
- [TikTok Profile Videos Scraper](https://console.apify.com/actors/F6ar6Hu5STLp5mdAf/source)
- [TikTok Profile Scraper pro](https://console.apify.com/actors/3fmkMmoCBQ4SBIIAN/source)
- [TikTok Audio Downloader 🎵](https://console.apify.com/actors/jHipu7fQihSVhBE3x/source)

## Snapchat Iteams:

- [Snapchat Video Downloader (Spotlight )](https://console.apify.com/actors/yKz99HNmn4AgmhPOf/source)
- [Snapchat Video  Details Scraper (Spotlight)](https://console.apify.com/actors/fyV48EkRqcNoeq2kH/source)
- [Snapchat Followers Scraper](https://console.apify.com/actors/PxBiNYw0mgZOagGyD/source)
- [Snapchat Profile     Scraper](https://console.apify.com/actors/siCUsZdm6xmc3g7HF/source)
- [Snapchat Profile Scraper  Mini](https://console.apify.com/actors/qhkQO51Cv6iHJxdAs/source)

## Instagram Iteams:

- [Instagram video Downloader + Scraper](https://console.apify.com/actors/zIpixF6ZjlbelQDrY/source)
- [Instagram Video Downloader (Soundlss)](https://console.apify.com/actors/QQkJuhIQp4pexakls/source)
- [Instagram Thumbnail Scraper Video & Reels](https://console.apify.com/actors/z8JOosBY8hlqiUthl/source)
- [Instagram Reels  Downloader](https://console.apify.com/actors/VRbovYCWXTZXuVaN2/source)
- [Instagram Profile URL to Username Converter & Extractor](https://console.apify.com/actors/FOApkedA1VuG6ncno/source)
- [Instagram Profile Scraper](https://console.apify.com/actors/5dvorBkg7ccX95wAg/source)
- [Instagram Post Videos Downloader](https://console.apify.com/actors/h95ZexZ0ifOX4JEYQ/source)
- [Instagram Followers Scraper](https://console.apify.com/actors/c55pdH9mCE02sj7Dg/source)
- [Instagram Audio Downloader](https://console.apify.com/actors/MQRNuEHUqKreEi8gI/source)
- [Instagram Video Scraper + Downloader](https://console.apify.com/actors/63Z5eSy3IxgdIEYOX/source)
- [Instagram Video  scraper Advanced](https://console.apify.com/actors/79ng2nukXLzUn0aWg/source)
- [Instagram Video Details  scraper](https://console.apify.com/actors/VLyBXSwQpHTFwUcds/source)
- [Instagram Reels Details scraper](https://console.apify.com/actors/oGR3xfeXTuIirhdlZ/source)
- [Instagram Followers Scraper Pro](https://console.apify.com/actors/MqW3EtUZXm6OHdvcI/source)

## Facebook Iteams:

- [Facebook reels Downloader  (Separate audio or video)](https://console.apify.com/actors/nuvIRaMeRIzz3cfxK/source)
- [Facebook Video Downloader advanced](https://console.apify.com/actors/2SU8ZuABbAVFNKMZa/source)
- [Facebook Video Details Scraper Advanced](https://console.apify.com/actors/umYouAXm92472jIdY/source)
- [Facebook Video Details Scraper](https://console.apify.com/actors/cQi4k63arffL6Cn0m/source)
- [Facebook Transcript & Subtitle scraper](https://console.apify.com/actors/hMNe1QYDOtcTc95qI/source)
- [Facebook Thumbnail Downloader Video & Reels](https://console.apify.com/actors/9SmYiqGTUia29Yd1Y/source)
- [Facebook Reels Downloader Advanced](https://console.apify.com/actors/3Zdnp9TnvltdoC44T/source)
- [Facebook Reels Details Scraper  Best and  Affordable](https://console.apify.com/actors/nuzr418MKJltywrCh/source)
- [Facebook Reels Details Scraper](https://console.apify.com/actors/OGBA89e5Ki6Y5amko/source)
- [Facebook Page Details Scraper](https://console.apify.com/actors/PL9nP9BrKDSsKwSZF/source)
- [Facebook Audio Downloader](https://console.apify.com/actors/uVrcf4OJ9VW8iCybQ/source)

## Amazon Iteams:

- [Amazon Search Scraper](https://console.apify.com/actors/YcgJR1WP1cHJhHzvH/source)
- [Amazon Product Details Scraper](https://console.apify.com/actors/1twpltijc10KFaVeb/source)