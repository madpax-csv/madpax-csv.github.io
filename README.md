# Maddy Paxson academic website (Quarto)

## Editing in RStudio
1. Open the folder as a project in RStudio (File > New Project > Existing Directory).
2. Edit any `.qmd` file (home = `index.qmd`). Add a headshot as `images/headshot.jpg` and uncomment the `image:` line in `index.qmd`.
3. The CV download button always exports the latest version of the Google Doc CV (the doc must stay shared as "Anyone with the link: Viewer"). The formatted CV text in `cv.qmd` is edited by hand.
4. Preview: click **Render** in RStudio, or run `quarto preview` in the Terminal tab.
5. Publish: run `quarto render` in the Terminal tab, then commit and push. GitHub Pages serves the `docs/` folder.

## GitHub Pages setup (one time)
Repo Settings > Pages > Source: "Deploy from a branch", Branch: `main`, Folder: `/docs`.
