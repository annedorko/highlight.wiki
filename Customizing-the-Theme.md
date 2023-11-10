Customizable files are now found under the `src/` folder in the project.

If you just want to modify data, focus on the `pages` and `resume` folders, where you can update all of your personal information.

However, for those of you interested in theming Highlight, you will want to explore the `templates` and `assets` folders, as well. 

## Customizing Fonts

First, upload your custom fonts to `src/assets/fonts/`

Next, customize the @font-face fonts set in `src/assets/css/fonts.css`

Finally, make sure to modify the `tailwindcss.config.js` file in the main folder to match the names of your new fonts.

## Customizing Output

Highlight uses [Jinja](https://jinja.palletsprojects.com/en/3.1.x/) for templating. You can modify the files under `src/templates/` to customize the HTML output.

* `layout.html` contains the site wrapper elements that persist page to page.

* `page.html` is for regular pages, whose content is found under `src/pages/`

* `resume.html` is for individual resumes, whose content is generated from the data under `src/resume/`

* `home.html` is the homepage of your site