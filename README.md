# snscrape and twitter-scraper alternative: X data with the SocialTap API

Working code for the SocialTap guides for snscrape and twitter-scraper users. Each program calls the published SocialTap SDK, catches the errors the endpoint can return by their classes and, on a list, walks its pages with a page and a credit guard.

Get an API key at [socialtap.dev/signup/](https://socialtap.dev/signup/?ref=gh-snscrape-alternative). Every account starts with 100 free credits.

## Python: replacing snscrape

snscrape has failed on every Twitter scrape since mid-2023, twint is archived, and twikit needs an account X can suspend. Here is X data in Python from one request, logged out.

The guide: [snscrape Alternative: Scrape Twitter (X) in Python in 2026](https://socialtap.dev/guides/snscrape-alternative/?ref=gh-snscrape-alternative)

```sh
cd python
pip install -r requirements.txt
export SOCIALTAP_API_KEY=<your key>
python x_posts.py
```

## Node.js: replacing twitter-scraper

The popular Node.js Twitter scrapers sign in with your X account or its cookies, and their own README warns the account can be banned. Here is X data from one request, logged out.

The guide: [Twitter Scraper for Node.js With No Login or Cookies](https://socialtap.dev/guides/twitter-scraper-node/?ref=gh-snscrape-alternative)

```sh
cd node
npm install
export SOCIALTAP_API_KEY=<your key>
node x_posts.mjs
```

The code here is generated from the SocialTap SDK's own examples, so it matches the published package.

## More from SocialTap

- For other libraries: [instaloader-alternative](https://github.com/SocialTapDev/instaloader-alternative) (Instaloader and instagram-private-api), [praw-alternative](https://github.com/SocialTapDev/praw-alternative) (PRAW and snoowrap), [tiktokapi-alternative](https://github.com/SocialTapDev/tiktokapi-alternative) (TikTokApi and tiktok-scraper) and [youtube-transcript-api-alternative](https://github.com/SocialTapDev/youtube-transcript-api-alternative) (youtube-transcript-api and youtube-transcript).
- The SDKs: [TypeScript](https://github.com/SocialTapDev/socialtap-node), [Python](https://github.com/SocialTapDev/socialtap-python) and [Go](https://github.com/SocialTapDev/socialtap-go).
- [Docs](https://socialtap.dev/docs/?ref=gh-snscrape-alternative), [pricing](https://socialtap.dev/pricing/?ref=gh-snscrape-alternative) and [the changelog](https://socialtap.dev/docs/changelog/?ref=gh-snscrape-alternative).
