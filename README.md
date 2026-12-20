# Universal Save

একটি ওপেন-সোর্স ভিডিও ডাউনলোডার (Flask + yt-dlp + ffmpeg)।

## চালানো
```bash
pip install -r requirements.txt
python app.py            # http://localhost:10000
python -m unittest discover -s tests -v
```
Docker: `docker build -t universal-save . && docker run -p 10000:10000 universal-save`

## Engine (`app.py` — ডাউনলোড ইঞ্জিন)
- প্ল্যাটফর্ম ডিটেকশন (YouTube, Facebook, Instagram, TikTok, X/Twitter, Vimeo, Reddit ইত্যাদি)
- একাধিক yt-dlp strategy ক্রমান্বয়ে চেষ্টা (desktop/mobile UA, YouTube client fallback)
- ফাইল মার্জ/HLS/DASH এর জন্য ব্যাকগ্রাউন্ড জব (`/api/jobs/<id>`)
- বাংলায় ব্যাখ্যামূলক এরর (লগইন, প্রাইভেট, geo, বট-ব্লক ইত্যাদি)

## NewPipe Java সার্ভিস (`newpipe-service/`)
- NewPipe Extractor v0.27.1 (GPL-3.0) `newpipe-service/vendor/`-এ আছে, অপরিবর্তিত।
- ছোট Java HTTP সার্ভিস `127.0.0.1:8081`-এ চলে (`/info?url=` বা `/info?q=`), শুধু Flask অ্যাপ ব্যবহার করে।
- YouTube লিংক/সার্চে প্রথমে এটি ব্যবহার হয়; ব্যর্থ হলে আগের Piped পথ, তারপর yt-dlp।
- Docker build-এ Gradle দিয়ে বানানো হয়; `start.sh` দুটো প্রসেস একসাথে চালায়।
- লোকালি চালাতে: `cd newpipe-service && ./gradlew installDist && ./build/install/newpipe-service/bin/newpipe-service`

## Cookies (ঐচ্ছিক)
বেশিরভাগ ভিডিওর জন্য cookies লাগে না। শুধু কিছু প্রাইভেট/লগইন-নির্ভর কনটেন্ট বা YouTube-এর বট-চেকের
ক্ষেত্রে সহায়ক। নিজের ব্রাউজার থেকে Netscape-format `cookies.txt` এক্সপোর্ট করে base64 করে env var-এ দিন:

```bash
base64 -w0 cookies.txt        # আউটপুটটি YTDLP_COOKIES_B64 হিসেবে Render/Docker-এ দিন
```
`cookies.txt` কখনো Git-এ commit করবেন না (`.gitignore`-এ আছে)।

## Keep-awake bot (Render free tier)
`.github/workflows/keep-render-awake.yml` GitHub Actions workflow প্রতি ১০ মিনিটে
`https://universal-save.onrender.com`-এ ping পাঠিয়ে সার্ভিসটিকে জাগিয়ে রাখে
(Render free tier ১৫ মিনিট ট্রাফিক ছাড়া ঘুমিয়ে যায়)। workflow-টি শুধু `main` ব্রান্চে
merge করলেই চালু হয়; Actions ট্যাব থেকে **Run workflow** দিয়ে ম্যানুয়ালি টেস্ট করা যায়।
URL বদলালে workflow ফাইলে `BASE` এডিট করুন।

## API
| Method | Path | বিবরণ |
|---|---|---|
| POST | `/api/fetch` | `{url}` — সরাসরি লিংক (200) অথবা জব (202, `job_id`) |
| GET | `/api/jobs/<id>` | জবের স্ট্যাটাস: `queued` / `running` / `done` / `error` |
| GET | `/api/proxy_video?stream_url=` | ভিডিও স্ট্রিম প্রক্সি |
| GET | `/api/health` | স্বাস্থ্য ও সাপোর্টেড প্ল্যাটফর্ম |
| GET | `/api/platforms` | সাপোর্টেড প্ল্যাটফর্মের তালিকা |
