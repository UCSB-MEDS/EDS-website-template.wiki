**Please note:** you may only use [**free** FontAwesome icons](https://fontawesome.com/search?o=r&m=free) on your websites.

## Adding icons via the YAML `icon` option

Provide the name of any free fontawesome icon to the `icon` YAML option. For example, here we add the [github icon](https://fontawesome.com/icons/github?f=brands&s=solid) to our navbar, which opens to the website's source code on GitHub, when clicked:

```
website:
   title: "EDS 123"
   navbar: 
      right: 
         - href: index.qmd
           text: Home
         - href: https://docs.google.com/document/d/1hoo2DEroXlqBhhc6LmnsYFe8_7IbHny5yk7yXLfQp-4/edit?tab=t.0
           text: Syllabus
           target: _blank # opens in new browser tab
         - href: https://github.com/UCSB-MEDS/EDS-website-template
           icon: github
           target: _blank
```

## Installing the Quarto fontawesome extension

If you want to use fontawesome icons anywhere else on your website (e.g. body, page footer, slides, etc.), you'll need to install the [Quarto fontawesome extension](https://github.com/quarto-ext/fontawesomehttps://github.com/quarto-ext/fontawesome?tab=readme-ov-file#installing) first, then use the [fontaweseom shortcode](https://github.com/quarto-ext/fontawesome?tab=readme-ov-file#using) (see next section) wherever you'd like the icon to appear. You'll need to install the extension for each project (repo) that you want to use icons in. 

**PLEASE NOTE: If you've created your website by forking this template, the fontawesome extension has already been installed (i.e. you do not need to do so again) and icons are ready to use!** 

## Adding icons using the fontawesome shortcode

To embed an icon, look up the icon's name on FontAwesome (again, only search the Free icons), then use the fontawesome shortcode:

```
{{< fa icon-name title="descriptive text for accessibility" >}}
```

Some examples:

```
{{< fa face-smile title="A smiling face" >}} # https://fontawesome.com/icons/face-smile?f=classic&s=solid
{{< fa laptop title="An open laptop" >}} # https://fontawesome.com/icons/laptop?f=classic&s=solid
{{< fa file-code title="A code file" >}} # https://fontawesome.com/icons/file-code?f=classic&s=solid
```

### Pay attention for icons in the `brands` collection

Some icons fall within the brands collection and must be prefixed with brands inside the shortcode. For example, the GitHub icon 👍 

```
{{< fa brands github title="The GitHub octocat logo" >}}
```

You can identify if an icon falls within the `brands` collection by clicking on its preview (e.g. the [github icon](https://fontawesome.com/icons/github?f=brands&s=solid)) and checking to see if the HTML class is `fa-brands`:

![github-icon](https://github.com/user-attachments/assets/ca98f2b0-cdba-44ee-a7a1-67ebedb8d26d)
