# Learn how ChatGPT works, with Andrej Karpathy

Study material made from five of Andrej Karpathy's videos and one of his small programs. Everything is in plain language, so you don't need to be a programmer.

**New here?** Start with the animation, then read presentation 02, then 05.

| Folder | What is inside |
|---|---|
| [`animation/`](animation/) | A 3D film that explains a tiny GPT from start to finish |
| [`presentation/`](presentation/) | One PDF for each video, with the main ideas and drawings |
| [`transcript/`](transcript/) | What is said in each video, as plain text |
| [`video/`](video/) | The subtitle files (`.srt`) for each video |

The numbers 01 to 05 mean the same video in every folder.

## The five videos

| No. | Video | Length | Presentation | Text |
|---|---|---|---|---|
| 01 | [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY) | 1 h 56 min | [PDF, 69 pages](presentation/01.%20Let's%20build%20GPT%20from%20scratch.pdf) | [Read](transcript/01.%20Let's%20build%20GPT%20from%20scratch.txt) |
| 02 | [Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) | 1 h | [PDF, 43 pages](presentation/02.%20Intro%20to%20LLMs.pdf) | [Read](transcript/02.%20Intro%20to%20LLMs.txt) |
| 03 | [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) | 2 h 14 min | [PDF, 74 pages](presentation/03.%20Lets%20build%20the%20GPT%20Tokenizer.pdf) | [Read](transcript/03.%20Lets%20build%20the%20GPT%20Tokenizer.txt) |
| 04 | [Let's reproduce GPT-2 (124M)](https://www.youtube.com/watch?v=l8pRSuU81PU) | 4 h 1 min | [PDF, 138 pages](presentation/04.%20Lets%20reproduce%20GPT-2%20124M.pdf) | [Read](transcript/04.%20Lets%20reproduce%20GPT-2%20124M.txt) |
| 05 | [Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI) | 3 h 31 min | [PDF, 121 pages](presentation/05.%20Deep%20Dive%20into%20Frontier%20LLMs.pdf) | [Read](transcript/05.%20Deep%20Dive%20into%20Frontier%20LLMs.txt) |

What each one is about:

- **01:** building a small ChatGPT-style model, one step at a time.
- **02:** what these models are, where they are going, and how they can be attacked. The easiest one to start with.
- **03:** how text is cut into the pieces a model can read, and what goes wrong there.
- **04:** rebuilding a real model from 2019, then making it fast. The most technical one.
- **05:** the full story of how ChatGPT is made, and how to use it well.

## The animation: The Name Factory

Open [`animation/The Name Factory.html`](animation/The%20Name%20Factory.html) with a double click. It opens in your web browser, works without internet, and takes about 13 minutes.

It explains [Karpathy's 200-line GPT program](https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95). The program reads about 32,000 real names, practises 1,000 times, then makes up 20 names of its own. The film shows this as a toy factory, with everyday things such as name cards, knobs, water taps, shopping receipts and a prize wheel.

**What you can do**

| To do this | Use this |
|---|---|
| Play or pause | Play button or `Space` |
| Go one step forward or back | Arrow buttons or `→` `←` |
| Jump to one of the 21 parts | **All parts** |
| See the real program next to the picture | **Show the code** |
| Change the speed | The **1×** button |
| Look around | Drag the picture |

The last part is a playground, where you can make names with the real trained model.

**Good to know**

- The scores, chances and names come from a real run of the program. A few small sums, such as the one with the water taps, use simple made-up numbers to show the idea.
- It was tested in Chromium (the base of Chrome and Edge), but not in Firefox, in Safari or on a real phone.
- It needs a browser that can show 3D. If yours can't, the page tells you.
- On a phone, turn the screen sideways.

## Transcripts and subtitles

- The text files have a time mark about once a minute, such as `[00:12:00]`, so you can find that moment in the video.
- They were made from the subtitle files. Some words were misheard, such as "Chachi PT" for ChatGPT.
- The MP4 files are not in `video/` at the moment (about 1.1 GB for all five). Use the links above to watch online. To use the subtitles offline, put each MP4 next to its `.srt` file and give both the same name. Most video players then find the subtitles by themselves.

## Credits

- The videos and the 200-line program are by [Andrej Karpathy](https://karpathy.ai). The presentations and the animation are unofficial study aids based on them.
- The animation uses [three.js](https://threejs.org) (MIT licence) and the Fredoka font (SIL Open Font License 1.1).
