# Crawling Chromium Dash for Chrome OS build targets

This will scrape [Chromium Dash](https://chromiumdash.appspot.com/serving-builds?deviceCategory=Chrome%20OS) for Chrome OS boards. Data scraped will include the board's codename, the board's highest mass production (MP) key, the board's brand names, and if the board is an AUP device.

The above data is required for our algorithms to bruteforce the recovery image's filename on Google's servers. The mass production often changes from older to newer builds. The AUP status is simply for analysis.

## Quickstart

Skip to step 4 if you've already initialized everything.

1. Clone the repository

```sh
$ git clone https://github.com/e9x/chrome-versions.git
> Cloning into chrome-versions...
$ cd chrome-versions
```

2. Install dependencies

```sh
$ npm install
```

3. Initialize the database

This will erase the previous database, if it exists.

```sh
$ npm run init
```

4. Run the crawler

```sh
$ npm run crawlTargets
```

This data can be found in the `cros_target` and `cros_brand` tables in `dist/chrome.db`.
