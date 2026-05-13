# YouTube Tools 🎥

A full-stack Spring Boot web application that provides useful YouTube utilities like:

- SEO Tag Generator
- Thumbnail Downloader
- Video Metadata Retriever

Built using Java, Spring Boot, Thymeleaf, Tailwind CSS, and YouTube Data API v3.

---

## Features

### 1. YouTube SEO Tag Generator
- Search videos using a title/keyword
- Fetch related videos
- Extract SEO tags from those videos
- Copy tags easily for content optimization

---

### 2. YouTube Thumbnail Downloader
- Accepts YouTube URL or Video ID
- Extracts video ID using Regex
- Generates high-quality thumbnail URL
- Allows thumbnail download

Supported URL formats:
- `https://www.youtube.com/watch?v=VIDEO_ID`
- `https://youtu.be/VIDEO_ID`
- `https://www.youtube.com/embed/VIDEO_ID`

---

### 3. Video Metadata Retriever
Fetch complete video details:
- Title
- Description
- Channel Name
- Published Date
- Tags
- Best Available Thumbnail

---

## Tech Stack

### Backend
- Java
- Spring Boot
- Spring MVC
- WebClient

### Frontend
- Thymeleaf
- HTML
- Tailwind CSS
- JavaScript

### API
- YouTube Data API v3

### Tools
- IntelliJ IDEA
- Maven
- Git & GitHub

---

## Project Structure

```text
src/main/java/com/YouTubeTools
│
├── Controller
│   ├── PageController
│   ├── ThumbnailController
│   ├── YouTubeTagsController
│   └── YouTubeVideoController
│
├── Service
│   ├── ThumbnailService
│   └── YouTubeService
│
├── Model
│   ├── SearchVideo
│   ├── Video
│   └── VideoDetails
│
└── YouTubeToolsApplication
```

---

## How It Works

### SEO Tags Flow
1. User enters video title
2. Search API finds related video IDs
3. Videos API fetches full metadata
4. Tags are extracted and displayed

---

### Thumbnail Flow
1. User enters URL or ID
2. Regex extracts video ID
3. Thumbnail URL generated:
```text
https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg
```

---

### Video Data Flow
1. User enters URL or ID
2. Extract video ID
3. Call Videos API
4. Display full metadata

---

## API Configuration

Create `application.properties`:

```properties
youtube.api.key=YOUR_API_KEY
youtube.api.base.url=https://www.googleapis.com/youtube/v3
youtube.api.max.related.videos=5
```

Get API key from:
https://console.cloud.google.com/

Enable:
- YouTube Data API v3

---

## Run Locally

Clone repo:

```bash
git clone https://github.com/yourusername/YouTubeToolsProject.git
```

Move into folder:

```bash
cd YouTubeToolsProject
```

Run:

```bash
mvn spring-boot:run
```

Open browser:

```text
http://localhost:8080
```

---

## Future Improvements
- Batch video tag extraction
- Export tags as CSV
- Video statistics (views, likes)
- Better exception handling
- API call optimization

---

## Author

**Shaik Sariya Niyaz**

LinkedIn: linkedin.com/in/shaiksariyaniyaz

GitHub: github.com/SariyaNiyaz

---
