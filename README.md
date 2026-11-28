# Fahat Yousuf · Engineering Portfolio

Personal engineering portfolio, hosted with GitHub Pages at
**https://fahat-yousuf.github.io/portfolio/**

## What's here

| File | What it is |
| --- | --- |
| `index.html` | The website (one page) |
| `assets/style.css` | All styling, including the print layout used for the PDF |
| `assets/img/` | Project photos |
| `assets/nozzle.svg` | Hero figure: ideal Mach number through the FlowLab example nozzle |
| `assets/recovery.svg` | Dual-deployment recovery sequence diagram |
| `portfolio.pdf` | PDF version of the site |
| `resume.pdf` | Current resume |

## Turn on GitHub Pages (one time)

1. Open the repo on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
3. Pick branch **main** and folder **/ (root)**, then **Save**.
4. After a minute the site is live at the address above.

## Updating

- **Text:** edit `index.html`. Each project is an `<article class="project">`.
- **Photos:** add the file to `assets/img/` and add a `<figure>` inside that project's `photos` block.
- **Video:** short clips (under ~20 MB) can go in `assets/video/` and use
  `<video src="assets/video/clip.mp4" controls muted playsinline></video>`; longer ones are better on YouTube.
- **PDF version:** open the site in Chrome → Print → *Save as PDF*, margins *Default*,
  background graphics on. The print layout is built into the stylesheet. Replace `portfolio.pdf` with the result.
- **Resume:** replace `resume.pdf`.

Fonts: Bitter and Fira Sans, both under the SIL Open Font License (see `assets/fonts/`).
