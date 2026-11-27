# 9 website aesthetics

Nine homepage styles so your site doesn't look AI-made, each built by Claude from one prompt, plus the prompts themselves.

Every example is the same made-up app, **Flowly**, redesigned nine ways, so you can compare styles like for like. The first page is the "before": a deliberately generic AI-made site.

**Live:** [zaina3.github.io/website-aesthetics](https://zaina3.github.io/website-aesthetics/) (the prompt library, with a copy button and a live example for each style)

## The before

<a href="https://zaina3.github.io/website-aesthetics/sites/00-ai-slop/"><img src="img/00-ai-slop.jpg" alt="The AI-made before page" width="100%"></a>

Purple-to-blue gradient text, a rocket emoji, glowing blobs on near-black, glass cards, a "New" pill, three icon cards and buzzword copy. Every choice on it is the statistically common one.

## The nine

| | |
|---|---|
| **1. Liquid glass**<br><a href="https://zaina3.github.io/website-aesthetics/sites/01-liquid-glass/"><img src="img/01-liquid-glass.jpg" alt="Liquid glass" width="100%"></a> | **2. Neo-brutalism**<br><a href="https://zaina3.github.io/website-aesthetics/sites/02-neo-brutalism/"><img src="img/02-neo-brutalism.jpg" alt="Neo-brutalism" width="100%"></a> |
| **3. Dot matrix**<br><a href="https://zaina3.github.io/website-aesthetics/sites/03-dot-matrix/"><img src="img/03-dot-matrix.jpg" alt="Dot matrix" width="100%"></a> | **4. Mesh gradient**<br><a href="https://zaina3.github.io/website-aesthetics/sites/04-mesh-gradient/"><img src="img/04-mesh-gradient.jpg" alt="Mesh gradient" width="100%"></a> |
| **5. Retro futurism**<br><a href="https://zaina3.github.io/website-aesthetics/sites/05-retro-futurism/"><img src="img/05-retro-futurism.jpg" alt="Retro futurism" width="100%"></a> | **6. Neo-Swiss**<br><a href="https://zaina3.github.io/website-aesthetics/sites/06-neo-swiss/"><img src="img/06-neo-swiss.jpg" alt="Neo-Swiss" width="100%"></a> |
| **7. Minimalism**<br><a href="https://zaina3.github.io/website-aesthetics/sites/07-minimalism/"><img src="img/07-minimalism.jpg" alt="Minimalism" width="100%"></a> | **8. Kinetic type**<br><a href="https://zaina3.github.io/website-aesthetics/sites/08-kinetic-type/"><img src="img/08-kinetic-type.jpg" alt="Kinetic type" width="100%"></a> |
| **9. Bento**<br><a href="https://zaina3.github.io/website-aesthetics/sites/09-bento/"><img src="img/09-bento.jpg" alt="Bento" width="100%"></a> | |

Each site plays its own page-load intro when you open it (add `?nointro` to the address to skip it). The recorded intros are in [`media/intros`](media/intros).

## The prompts

[`prompts/detailed.md`](prompts/detailed.md) has all nine, ready to paste into Claude. Each one sets:

- the brief: your name, what it does, who it's for, the main action
- the look: exact palette (hex), fonts, and layout
- one signature move and the page-load intro
- a "do not" list of AI-made tells
- the gold standard: built to be judged like an **Awwwards Site of the Day** (Design 40%, Usability 30%, Creativity 20%, Content 10%), with a self-review that fixes problems until it scores 9 out of 10

Shorter versions that fit in one Instagram DM are in [`prompts/short-dm-versions.md`](prompts/short-dm-versions.md).

## What's in here

```
index.html            the prompt library (copy buttons, links to each live example)
sites/00-ai-slop/     the "before" page
sites/01-…/ to 09-…/  the nine redesigns, one self-contained HTML file each
img/                  preview screenshots
media/intros/         the recorded page-load intros (MP4)
prompts/              the prompts and the ManyChat DM text
```

Everything is plain HTML, CSS and JavaScript with Google Fonts. No build step, no dependencies: open any `index.html` in a browser.
