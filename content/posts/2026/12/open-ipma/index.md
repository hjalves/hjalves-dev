---
title: "Open IPMA"
date: 2026-12-08T15:07:27Z
description: "Open IPMA: a fast, clean weather app for Portugal"
---

## A fast, clean weather app for Portugal

In Portugal the go-to source for the weather is [IPMA](https://www.ipma.pt/), the national weather service. Their official app, though, kept annoying me. It was slow, and often buggy.

Since the data is public, I wondered how hard it would be to build the app I wanted on top of it. The answer is [Open IPMA](https://open-ipma.github.io). It's not affiliated with IPMA: the data is all theirs, I just put a different front end on it.

![Mobile Screenshot](screenshot.png "400")

It has a 48-hour and 10-day forecast, live station observations, warnings with optional push alerts, and a district map. It's in Portuguese and English, works offline, and installs to your Home Screen.

## How it's built

It's plain HTML and JavaScript on GitHub Pages, with no framework and no build step. Your browser fetches the data straight from IPMA's API. The one server-side piece is a small Cloudflare Worker that checks for new warnings every five minutes and sends push alerts.

I didn't write any of its code by hand. I built Open IPMA with Claude.

Try it at [open-ipma.github.io](https://open-ipma.github.io). The code is at [github.com/open-ipma](https://github.com/open-ipma).
