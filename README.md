# shivangitripathi2712.github.io

My academic website. GitHub Pages builds it automatically with Jekyll. **You never edit HTML.**
Edit one text file on GitHub, click *Commit changes*, and the site updates in about a minute.

| To change…                         | Edit this file              |
|------------------------------------|-----------------------------|
| Updates                            | `_data/news.yml`            |
| Papers                             | `_data/publications.yml`    |
| Research projects (full details)   | `_data/research.yml`        |
| Honors & Awards page               | `_data/awards.yml`          |
| Research interests (home page list)| `_data/interests.yml`       |
| Teaching                           | `_data/teaching.yml`        |
| Experience                         | `_data/experience.yml`      |
| Education                          | `_data/education.yml`       |
| Name, email, links, advisor link, CV PDF | `_config.yml`         |
| Photo                              | replace `assets/img/profile.jpg` |

## Add an update
Open `_data/news.yml`, click the pencil icon, and paste this anywhere in the list:

```yaml
- date: 2027-01
  text: >-
    Presented **MS-CAPS** at EACL 2027 in Athens.
```
Items are sorted by date automatically. Only the month is shown.

## Add a paper
Copy one block in `_data/publications.yml` and edit it. Add `pdf:` or `code:` links to show those buttons.


## Research interests
Each item in `_data/interests.yml` links to a project on the Research page. Set `link:` to that project's `id:` from `_data/research.yml`.

## Tip
YAML is picky about spaces: keep the same indentation as the other items, and do not use tabs.
If the site stops updating, open the repo's **Actions** tab to see the error message.

## Pages
- `index.html` — home (bio, research interests, education/experience, news with a "Show all" button)
- `research.html` (project details), `publications.html`, `awards.html`, `teaching.html`, `cv.html`, `news.html`
- To change the bio text, edit `index.html` (the paragraphs near the top).
