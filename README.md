# Berry

Berry is a personal AI assistant with expert modes (Business, Stocks & markets, Technology, Web design, Code, Marketing, Writing, Productivity, Custom), live markets, a school inventory, voice input and 14 accent voices.

Live site: https://clyde-max.github.io/Berry/

## Turn on answers (free)

On this website Berry answers with Google Gemini's free tier. No card and no billing are needed.

1. Go to https://aistudio.google.com/apikey, sign in with Google, and click **Create API key**.
2. Open `index.html` on GitHub, click the pencil icon, find the line `const GEMINI_KEY='';` and paste your key between the quotes.
3. Click **Commit changes**. After a minute, everyone who opens the site gets answers.

To keep others from using your key on their own sites, open the key in Google Cloud Console → APIs & Services → Credentials, and under **Application restrictions** choose **Websites** and add `https://clyde-max.github.io/*`.

The free tier has a daily limit. When it runs out, Berry says it's being rate limited until the next day. Google may use free-tier prompts to improve its products, so don't type private information.

## Voice

Use Chrome or Edge. Pick English, Hindi, Gujarati or Marathi next to the mic and tap it to talk. Turn on spoken replies and choose an accent in Settings.
