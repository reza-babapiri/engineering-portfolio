# Reza Babapiri — Engineering Portfolio

A complete static portfolio for **https://reza-babapiri.github.io/engineering-portfolio/**.

17 documented case studies across mechanical design, embedded robotics, control systems, automotive simulation and computer vision. This edition includes the Industrial Sheet Metal Enclosure and Planetary Gearbox/Carrier FEA case studies.

## Run locally

Open `index.html` in a browser. No package installation, build command, backend or environment variables are required. Project filtering works directly from the HTML, including when opened from a local file.

## Publish to the existing GitHub repository

1. Clone `https://github.com/reza-babapiri/engineering-portfolio.git` with GitHub Desktop.
2. Copy the **contents** of this folder into that repository's root, replacing matching files and merging directories. Keep the clone's `.git` directory.
3. Commit the changes on `main`, then **Push origin**.
4. In GitHub **Settings → Pages**, use **Deploy from a branch → main → /(root)**.
5. Wait for the Pages deployment to succeed, then open the portfolio URL above.

The accompanying Persian HTML guide gives detailed instructions and a browser upload alternative. The website ZIP is a delivery container; extract it before copying its contents into the repository.

## Contents

- `index.html` — responsive homepage with search and discipline filters
- `projects/` — 17 complete case-study pages with section navigation and expandable evidence images
- `projects.json` — 17 project metadata objects
- `assets/projects/` — existing original project images and clearly identified illustrative workflows
- `assets/fonts/` — local Inter font and its SIL Open Font License
- `pdfs/` — five category PDFs, the portfolio overview and the enclosure report
- `reports/` — enclosure technical report
- `code/` — original shared source material and the existing Buck converter source archive
- `docs/` — original documentation retained for provenance
- `.nojekyll` — static GitHub Pages marker
- `.gitattributes` — portable source text and binary asset handling

The mechanical category PDF contains its two earlier projects; the enclosure report is a separate PDF. PDF contents were preserved rather than regenerated for this visual redesign.

## Evidence and limitations

The complete technical narratives, project metadata, original assets, reports and code are preserved from the supplied portfolio. Professional, personal and academic contexts remain labelled. The enclosure is an educational preliminary design, with no claim of fabrication, production release or physical validation. Original university credits and source-document limitations remain visible. Confidential employer drawings are not included.

## Maintain the portfolio

To add a project, add its page and evidence files, a homepage card and a `projects.json` entry. Update the homepage/header count and filter counts consistently. Preserve stable filenames so existing shared project URLs continue to resolve.

Site interactions use plain JavaScript. Fonts are bundled locally; no analytics or third-party application dependencies are used. All paths are relative to support GitHub Pages under `/engineering-portfolio/`.

## Official publishing documentation

- https://docs.github.com/en/desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Featured project: Planetary Gearbox (November 2026)

- Featured case study: `projects/planetary-gearbox.html`.
- Home-page hero and first mechanical-design card point to the completed **digital CAD + FEA case study**, not to a future project.
- Real, tightly cropped SOLIDWORKS assembled gearbox capture: `assets/projects/planetary-gearbox-assembly.webp`.
- Original ANSYS Mechanical local carrier mesh: `assets/projects/planet-carrier-local-mesh.jpg`.
- Original SOLIDWORKS exploded-view MP4, ANSYS von Mises and deformation results, mesh-sensitivity chart, and technical report are included in the public repository.
- Results are model-specific and preliminary: **105.40 MPa** recorded peak von Mises and **0.0063473 mm** recorded maximum displacement. The assumed material's nominal yield-stress ratio is not a validated service safety factor.
- The gearbox has been removed from the public *On the workbench / In progress* roadmap. The V6 engine and robotics work remain as described there.

The project is a documented self-directed digital engineering exercise. No physical prototype, contact or fatigue validation, or manufacturing release is claimed.

## Cryogenic Support FEA validation (November 2026)

A new, deliberately secondary **independent numerical validation study** is documented at `projects/cryogenic-support-validation.html` with technical detail in `reports/Cryogenic_Support_FEA_Validation_Report.md`. It verifies heat flow, axial deformation and midspan stress against analytical results and records mesh sensitivity and one-way thermal-to-structural loading. The cover is a **labeled vector visualization**, not a solver capture. Original ANSYS screenshots form part of a separately prepared eight-page author PDF. This project is educational: no physical testing, cryogenic material qualification or industrial hardware design is claimed.

## Laminar Pipe Flow CFD verification (December 2026)

- Case study: `projects/laminar-pipe-flow-cfd.html`.
- Technical report: `reports/Laminar_Pipe_Flow_CFD_Report.md`.
- 2,000 / 8,000 / 32,000 structured cells; analytical comparisons, GCI and conservation. Public charts reconstructed from numerical XY exports. Native solver files remain private.
- Educational numerical verification only. Entrance length remains mesh-sensitive. Existing category PDFs and overview are unchanged.
