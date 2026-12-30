<p><picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.webp">
  <img src="assets/banner-dark.webp" width="100%" alt="Daniel Gordon, AI engineer">
</picture></p>

I build AI tools at Guidepoint in Toronto, and I co-founded TellTours, an app that tells you about the places you walk past. In October 2026 a search I ran on Canada's national supercomputers found three base sequences nobody had found before.

[Portfolio](https://danielgordon.vercel.app) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/daniel-gordon2) &nbsp;·&nbsp; [gordondan2@gmail.com](mailto:gordondan2@gmail.com)

## Guidepoint

I'm an AI intern on the team that builds AI for the rest of the company. I've finished two tools since I started in September 2026, and both took over work a team was doing by hand.

A lot of it runs on decision models. They pick one answer from a list and say how sure they are, so the clear cases go straight through and a person gets the rest. I mostly use the ones from Perplexity, OpenAI and Microsoft. The code is private.

## TellTours

<p><picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/telltours-light.webp">
  <img src="assets/telltours-dark.webp" width="100%" alt="Four screens from the TellTours app: a story playing on the map, places nearby, planning a tour, and places visited">
</picture></p>

You walk, cycle or drive, and it tells you the story of each place as you reach it, in nine languages. I work on the app, the servers and the AI. It's in beta on iPhone and Android at [telltours.com](https://telltours.com).

- By default, stories are written and spoken by models on the phone, so they don't need a call to a model on our servers.
- AI models make things up, so stories are checked against their sources before you hear them. In a test of 376 stories, the check cut 6.5% of the sentences.
- I built a library of more than 13,000 facts about Toronto and Las Vegas, each saved with the passage it came from.

It's React Native and Expo, with Node.js on Google Cloud Run and Firestore. More than 2,400 automated tests cover the app and the backend.

## Base sequences

<p><picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/bs47-light.svg">
  <img src="assets/bs47-dark.svg" width="100%" alt="The base sequence BS(47,46), drawn as four rows of plus and minus ones">
</picture></p>

This is BS(47,46), the longest of the three. Solid green squares are +1 and faint ones are −1. Slide a copy of each row along by any number of places, multiply what lines up and add it all together, and you always get zero.

Mathematicians think these exist at every length, but nobody has proved it, so each length has to be found. The unbroken list stopped at BS(44,43). I built and ran a C++ search across four supercomputers that added BS(45,44), BS(46,45) and BS(47,46). It used over two million core-hours. A Claude Code agent handled the daily routine of reading finished jobs, checking any hit with a separate program and sending out the next batch.

The paper, with Ilias Kotsireas, is submitted and hasn't been peer reviewed yet. You can [check the sequences yourself](https://github.com/DanielGord0n/base-sequence-search#check-it-yourself) in a few seconds.

## Before that

**MCG**, 2025 to 2026. I led a team of six building a 3D person who stands on a company's website and answers visitors out loud from the company's own documents. When only 1 question in 11 was finding anything, I traced it to about 4,350 stored passages that had been indexed as gibberish and rebuilt how the documents were read.

**WellnessLiving**, 2026. I took an internal AI app from prototype to production on AWS with Terraform and automated its deployments.

I'm finishing a degree in computer science and management at Wilfrid Laurier University, and I graduate in April 2027. I mostly write Python, TypeScript and C++.
