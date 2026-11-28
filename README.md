# Fahat Yousuf · Engineering Portfolio

Aerospace engineering student at USC Viterbi. This repo is the source for my portfolio website.

**Live site:** https://fahat-yousuf.github.io/portfolio/

**PDF version:** [portfolio.pdf](portfolio.pdf) · **Resume:** [resume.pdf](resume.pdf)

## Projects on the site

- **Rocket recovery and propulsion, USC Rocket Propulsion Laboratory.** Main parachute rigging, deployment bag and pyro release for Rocky Raccoon II, plus Kiwi solid motor testing.
- **FlowLab nozzle design tool.** Quasi-1D nozzle design and simulation in MATLAB, Python and JavaScript, built with Jamie Miller. [Live app](https://fahat-yousuf.github.io/FlowLab/) · [Code](https://github.com/Fahat-Yousuf/FlowLab)
- **F-22 RC aircraft.** Modified, 3D-printed and flew a twin-EDF model.
- **Neural probe fabrication.** CHIPS Semiconductor Technician Fellowship, USC cleanroom.
- **Freeway electrical design.** Caltrans District 7 ITS work.
- **HACKMESA.** Co-founded a hackathon that grew to 23 California community colleges.

## Repository layout

| Path | Contents |
| --- | --- |
| `index.html` | The website (a single page) |
| `assets/style.css` | Styles for screen, mobile and the print layout used to make the PDF |
| `assets/img/` | Project photos and FlowLab screenshots |
| `assets/video/` | Test videos (MP4) and their still frames, which the PDF shows instead |
| `assets/nozzle.svg` | Top-of-page figure: ideal Mach number through the FlowLab example nozzle |
| `assets/recovery.svg` | Dual-deployment recovery sequence diagram |
| `assets/fonts/` | Bitter and Fira Sans, under the SIL Open Font License |
| `portfolio.pdf` | PDF version of the site |
| `resume.pdf` | Current resume |

## Updating the site

The site is served by GitHub Pages from the `main` branch, so every push goes live in a minute or two.

- **Text:** edit `index.html`. Each project is an `<article class="project">`.
- **Photos:** add the file to `assets/img/`, then add a `<figure>` inside that project's `photos` block.
- **Videos:** keep clips short and compressed (a few MB). Put the MP4 and a still frame in `assets/video/` and copy an existing `<figure class="vid">` block. Long videos are better on YouTube.
- **PDF version:** open the site in Chrome, choose Print, then Save as PDF with background graphics on. The print layout is built into the stylesheet. Replace `portfolio.pdf` with the result.
- **Resume:** replace `resume.pdf`.
- **Styles not updating?** Browsers cache the stylesheet. Bump the number in `style.css?v=…` in `index.html`.

## Contact

kabbofy@gmail.com · [LinkedIn](https://linkedin.com/in/fahatyousuf)
