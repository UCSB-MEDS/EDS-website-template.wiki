When you're ready to add a new webpage, you'll need to: 

1. **Add a new `.qmd` file to your project.** Do so using either the **New File** > **Quarto Doc** button in the RStudio files pane, or in the Terminal using the `touch my-new-file.qmd` command (be sure you're in the correct location using `pwd` and `cd`).
2. **Update `_quarto.yml`, which is the website configuration file.** This defines the structure / layout of our website (along with other project-level metadata). Add pages under the `navbar:` option (see below). Each new page should begin with a hyphen `-` and should have an `href` value (which accepts either a URL or the file path to the `.qmd` file you'd like it to open to), along with a `text` and / or `icon` value, which will appear as the clickable button in your navbar.
- You may also create dropdown menus by following the structure used to define the `course materials` item, below

```
website:
  # ~ additional YAML omitted for brevity ~
  title: "EDS 123"
  navbar:
    right: # move navbar items to the `right` or `left`
      - href: index.qmd
        text: home
      - text: syllabus
        href: https://docs.google.com/document/d/1hoo2DEroXlqBhhc6LmnsYFe8_7IbHny5yk7yXLfQp-4/edit?usp=sharing
        target: _blank
      - text: course materials
        menu:
          - text: week 1 (DD/MM)
            href: course-materials/week1.qmd
          - text: week 2 (DD/MM)
            href: course-materials/week2.qmd
```

**PLEASE NOTE:** YAML spacing is super picky! You must have your spaces / tabs correct, or your website will throw an error when you attempt to preview or render.