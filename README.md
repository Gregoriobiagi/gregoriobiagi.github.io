# My portfolio website

Built with Jekyll and hosted for free on GitHub Pages.

## Where to edit what

| I want to change...              | Edit this file                         |
|----------------------------------|----------------------------------------|
| My name, email, links            | `_config.yml`                          |
| The "about me" text              | `index.html` (the paragraph "Write two or three sentences...") |
| The project groups               | `_data/sections.yml`                   |
| A project                        | a file in `_projects/`                 |
| Colours and fonts                | `assets/css/style.css` (the `:root` block at the top) |

## Add a new project
1. Open the `_projects` folder on GitHub and click **Add file → Create new file**.
2. Name it like `04-my-new-project.md`.
3. Copy the contents of `01-example-featured.md`, paste, and change the text.
4. Click **Commit changes**. The site updates in about a minute.

## Add a picture
Upload it into `assets/img/` (Add file → Upload files) and point to it with
`image: /assets/img/your-picture.jpg` in the project file.
