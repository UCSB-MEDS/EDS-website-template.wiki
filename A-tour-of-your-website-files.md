## A quick overview of some of the important files and directories that make up a Quarto website

### In your root directory: 

1. **`index.qmd` renders your website’s landing page.** Whatever you add to this file will be the first content visitors see when they visit your site. Update the content of `index.qmd` (or any other website page) using [markdown](https://quarto.org/docs/authoring/markdown-basics.html) and / or HTML (you can mix and match both on the same page), add and execute code chunks and embed outputs, etc. _**Importantly**, do not change the name of `index.qmd` – this is the default / expected name given to website landing / home pages. If you change the name of this file, you risk breaking your (eventual) deployment._

2. **`_quarto.yml` is your website configuration file.** Any document rendered within your project directory will automatically inherit the metadata defined in this project-level configuration file (though you can control metadata on a page-by-page basis by making edits to an individual page’s YAML, which will override any options specified in `_quarto.yml`). Importantly, this is where you define your website’s structure (e.g. your navbar, sidebar, footer, etc.).

3. **`.nojekyll` is a hidden file that's required to disable some processing of HTML files that GitHub does by default (necessary for a GitHub Pages deployment).** You do not need to edit this file, and can pretend that it's not there :) 

4. **The `docs/` folder is where your rendered website deploys from.** When you "Build" your Quarto website, all of your editable website files (e.g. `.qmd`, `.yml`, `.scss`, etc.) are converted into file formats that your web browser can interpret and deploy (e.g. `.html`, `.json`, .`css`, etc.). These converted files are saved to this `docs/` folder, and GitHub Pages points to this `docs/` folder for deployment. _**Do not edit / move files inside this `docs/` folder, or your risk breaking your deployment.**_

5. **`meds-website-styles.scss` is a stylesheet** containing both Sass variables and CSS rules for customizing the appearance of your **Quarto website**. Check out [Quarto's Sass variables](https://quarto.org/docs/output-formats/html-themes.html#sass-variables) for additional theming options.

6. **`meds-slides-styles.scss` is a stylesheet** containing both Sass variables and CSS rules for customizing the appearance of your **Quarto presentations**, should you decide to build any slide-based lecture materials using Quarto. Quarto presentations are built on top of [reveal.js](https://revealjs.com/) and have slightly different [Sass variables](https://quarto.org/docs/presentations/revealjs/themes.html#sass-variables) that Quarto websites.

7.  **[`.gitignore`](https://git-scm.com/docs/gitignore#:~:text=A%20gitignore%20file%20specifies%20intentionally,gitignore%20file%20specifies%20a%20pattern.) is a place where we can specify any files that we don’t want Git to track (i.e. that we want Git to ignore).** This is not a “Quarto thing,” but rather a valuable file that lives inside git directories. One common use is to add any large data files that you don’t want to accidentally push to GitHub (GitHub isn’t designed to handle LARGE files).

8. **`assignments.qmd`, `resources.qmd` are additional pages linked in the navbar.** You may modify or delete these. Remove them from your website or change the order in which they appear in your navbar by updating `_quarto.yml`.

### Inside the `course-materials/` directory: 

All of these materials are an optional starting point for building out additional pages on your course website. You are welcome to modify, move, or delete any of these files. I've found it easiest to organize materials by week, where each week page (e.g. `week1.qmd`, `week2.qmd`) is a submenu item of the `course materials` navbar menu. Assignments, lecture and discussion materials, labs, and any keys are organized within subdirectories inside `course-materials/`, (though you are welcome to change this however it best suits you / your course).