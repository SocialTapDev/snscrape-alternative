# snscrape and twitter-scraper alternative: X data with the SocialTap API

Working code for the SocialTap guides for snscrape and twitter-scraper users. Each program calls the published SocialTap SDK, catches the errors the endpoint can return by their classes and, on a list, walks its pages with a page and a credit guard.

Get an API key at https://socialtap.dev/signup/. Every account starts with 100 free credits.

## Python: replacing snscrape

snscrape has failed on every Twitter scrape since mid-2023, twint is archived, and twikit needs an account X can suspend. Here is X data in Python from one request, logged out.

The guide: [snscrape Alternative: Scrape Twitter (X) in Python in 2026](https://socialtap.dev/guides/snscrape-alternative/)

```sh
cd python
pip install -r requirements.txt
export SOCIALTAP_API_KEY=<your key>
python x_posts.py
```

## Node.js: replacing twitter-scraper

The popular Node.js Twitter scrapers sign in with your X account or its cookies, and their own README warns the account can be banned. Here is X data from one request, logged out.

The guide: [Twitter Scraper for Node.js With No Login or Cookies](https://socialtap.dev/guides/twitter-scraper-node/)

```sh
cd node
npm install
export SOCIALTAP_API_KEY=<your key>
node x_posts.mjs
```

The code here is generated from the SocialTap SDK's own examples, so it matches the published package.
