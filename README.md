# Ram K. Raman

**CEO and Co-founder, [Voxarc Lab Inc.](https://voxarclab.io)**  
**CEO, Polarify Consulting Inc.**

This page is a public index of five products. The source repositories linked below are public.

## Adversa

AI red-teaming for systems a team owns or is authorized to test. The console runs signed probes, keeps the transcript, and asks a person to confirm a finding. Published by Ramprakash Kalyanaraman.

**Stack.** Python and FastAPI, TypeScript and React, PostgreSQL, object storage, a Redis job queue, container sandboxes, Docker Compose, and Helm.

**Status.** Phase 1 demo, with the hosted console live. The repository says the demo judge is a fixture, does not claim a live Groq result, and leaves voice, web chat, multimodal probes, production single sign-on, and the Jira, GitHub, and AgentLedger connectors off unless their credentials are set.

**Screenshots.** From the Northwind demo in [`docs/screenshots`](https://github.com/voxarclab-byte/adversa/tree/main/docs/screenshots). The console in these captures is `http://127.0.0.1:43110`, and scores that name a judge say Fixture judge.

<p>
  <img alt="Adversa attack library in the Northwind demo" src="https://github.com/voxarclab-byte/adversa/raw/main/docs/screenshots/03-attack-library.png" width="420">
  <img alt="Adversa confirmed findings in the Northwind demo" src="https://github.com/voxarclab-byte/adversa/raw/main/docs/screenshots/08-findings.png" width="420">
</p>

**Links**

- Source: https://github.com/voxarclab-byte/adversa
- Console: https://adversa-eight.vercel.app
- App Store: https://apps.apple.com/us/app/adversa/id6841237156
- Google Play (`com.ramprakash.adversa`): https://play.google.com/store/apps/details?id=com.ramprakash.adversa

## AgentLedger / Inferix

Plans an agent workflow from a plain-language activity and tracks token cost. The public repository is AgentLedger: an agent economics control plane that shows what calls already cost, forecasts burn from a sample of traces, and turns an activity into a workflow, a platform choice, a token plan, and an ROI. The deployed site titles itself Inferix (“See, predict, and cut agent token spend.”). The App Store listing is Inferix, “Plan & track AI agent costs.”

**Stack.** Next.js, React, TypeScript, Tailwind CSS, Capacitor, Supabase Auth, and Postgres. With no database URL the app uses a local SQLite file.

**Status.** The web app is deployed. The repository says no store build is submitted from that repo, and the Capacitor app id defaults to `app.agentledger` (that id is not on Google Play). Google Play does have a listing for `io.voxarc.agentledger`. The name Inferix is on the live site and the App Store listing. The public repository uses the name AgentLedger.

**Screenshots.** The repository includes brand artwork and no interface screenshots.

<p>
  <img alt="AgentLedger wordmark from the repository" src="https://github.com/agentledger-app/agentledger/raw/main/public/brand/logo-horizontal.png" width="280">
</p>

**Links**

- Source: https://github.com/agentledger-app/agentledger
- Web: https://agentledger-app.vercel.app
- App Store (Inferix): https://apps.apple.com/us/app/inferix/id6840523879
- Google Play (`io.voxarc.agentledger`): https://play.google.com/store/apps/details?id=io.voxarc.agentledger

## Arxion

A research reader from Polarify Consulting Inc. It answers “what happened in AI today?” from the live arXiv feed, in plain language, with the original paper attached. When a judgment has not been made, the label is **Not assessed**. Ram K. Raman is named in the repository as chief executive officer.

**Stack.** Next.js, React, TypeScript, Tailwind CSS, and Capacitor. Papers come from the public arXiv API, with OpenAlex and Semantic Scholar for affiliations and citation counts. Interests, bookmarks, and alerts stay on the device. There is no account.

**Status.** The web app is live, and the App Store listing is live. The repository’s store file is a submission checklist for the owner. Google Play has no listing for the bundle id `io.arxion.app`. The iOS and Android projects are Capacitor shells pointed at a deployed origin.

**Screenshots.** From [`store/screenshots`](https://github.com/voxarclab-byte/arxion/tree/main/store/screenshots). The listing notes say these were captured from the running app with real arXiv records.

<p>
  <img alt="Arxion today view on desktop" src="https://github.com/voxarclab-byte/arxion/raw/main/store/screenshots/desktop_today.png" width="420">
  <img alt="Arxion paper view on a phone" src="https://github.com/voxarclab-byte/arxion/raw/main/store/screenshots/mobile_paper.png" width="220">
</p>

**Links**

- Source: https://github.com/voxarclab-byte/arxion
- Web: https://arxion-kohl.vercel.app
- App Store: https://apps.apple.com/us/app/arxion/id6840837362

## Vaak

On-device transcription of spoken English, Hindi, and Tamil into an English transcript. English is written down as spoken. Hindi and Tamil are translated into English, and the original wording is kept beside that translation. Mixed Hinglish and Tanglish are handled on a best-effort basis. In the default mode everything runs in the browser: no server and no API key, and audio is not uploaded.

**Stack.** Vite, React, TypeScript, and Tailwind CSS. In-browser speech uses Transformers.js with quantized Whisper. Optional Groq, OpenAI, and Gemini keys stay in local storage and are sent only to the provider the person chooses. The repository includes an Android project. The privacy page describes an iPhone build that uses on-device Apple speech recognition.

**Status.** The static site is deployed. The Play package id in the repository is `io.voxarc.vaak`, and that Google Play listing is live. The App Store listing is Vaak: Meeting Notes. The repository has icons and sample audio, and no interface screenshots.

**Links**

- Source: https://github.com/voxarclab-byte/vaak
- Web: https://waxen-arbor-9wgb.here.now/
- App Store: https://apps.apple.com/us/app/vaak-meeting-notes/id6838611636
- Google Play (`io.voxarc.vaak`): https://play.google.com/store/apps/details?id=io.voxarc.vaak

## Voxarc Feed

An Arctic and AI news feed from Voxarc Lab. The native app is a bundled Capacitor shell: the UI lives in `www/` and does not load a remote page. Briefings start from Voxarc Lab’s published LinkedIn posts and can refresh from a published feed file, with a bundled copy kept for offline reading. The topic catalog marks Arctic security, AI governance, and critical minerals as active desks. Further desks, including energy, trade, semiconductors, and space, are marked coming soon until the loaded feed contains an item for that desk.

**Stack.** Capacitor for Android and iOS, with HTML, CSS, and JavaScript in the app. The companion web repository is a static site.

**Status.** The web app is published on GitHub Pages. The Play package id in the native repository is `io.voxarc.app`, and that Google Play listing is live. Neither repository contains a capture of the feed screen. The image below is the welcome art shipped in the web repository. The public App Store developer page that lists Adversa, Arxion, Inferix, and Vaak does not list Voxarc Feed, and neither feed repository records an App Store URL.

<p>
  <img alt="Voxarc Feed welcome art from the web repository" src="https://github.com/voxarclab-byte/voxarc-feed-web/raw/main/img/welcome.jpg" width="420">
</p>

**Links**

- Native source: https://github.com/voxarclab-byte/voxarc-feed
- Web source: https://github.com/voxarclab-byte/voxarc-feed-web
- Web: https://voxarclab-byte.github.io/voxarc-feed-web/
- Google Play (`io.voxarc.app`): https://play.google.com/store/apps/details?id=io.voxarc.app

## About

Ram K. Raman is CEO and Co-founder of Voxarc Lab Inc. and CEO of Polarify Consulting Inc.

[LinkedIn](https://www.linkedin.com/in/ram-k-0b3b752a8/)

## Source

- [adversa](https://github.com/voxarclab-byte/adversa)
- [agentledger](https://github.com/agentledger-app/agentledger)
- [arxion](https://github.com/voxarclab-byte/arxion)
- [vaak](https://github.com/voxarclab-byte/vaak)
- [voxarc-feed](https://github.com/voxarclab-byte/voxarc-feed)
- [voxarc-feed-web](https://github.com/voxarclab-byte/voxarc-feed-web)
