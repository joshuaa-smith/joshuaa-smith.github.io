# Joshua Smith | Chemical Engineering Portfolio

Joshua Smith is a chemical engineering undergraduate at Brigham Young University, with expected graduation in April 2030. This site uses Jekyll and the al-folio theme.

## Preview locally

Use Ruby 3.3.14 with Bundler 4.0.6, Node.js 20, and ImageMagick for responsive photo assets. On Windows, the repository’s Docker Compose setup is also available.

```sh
bundle install
npm ci
bundle exec jekyll serve
```

Open <http://localhost:4000/>. For a production build, run `JEKYLL_ENV=production bundle exec jekyll build` in a POSIX shell. The deploy workflow builds with the same settings and checks local links before publishing.

## Update content

- **About.** Edit [`_pages/about.md`](_pages/about.md).
- **Engineering projects.** Copy the [project template](docs/templates/engineering-project.md) into `_projects/` as a lowercase, hyphenated filename such as `project-title.md`. Replace the title, description, and section prompts. The detail page and Projects list are generated automatically.
- **Research.** Copy the [research template](docs/templates/research-entry.md) into `_research/` and fill it with material cleared for public release. The Research list picks up the entry automatically.
- **Professional development.** Add a heading and course details to [`_pages/professional-development.md`](_pages/professional-development.md). For completed work, include the issuer and verified completion date. If you have a certificate you can share, link to its verification page or put the approved PDF in `assets/pdf/`.
- **Resume.** Add a public copy at `assets/pdf/joshua-smith-resume.pdf`. The [Resume page](_pages/resume.md) automatically shows the PDF preview and direct link when that file is present. Change `resume_pdf` in the page’s front matter if you use another filename. For a preview that also works in browsers without an embedded PDF viewer, set `resume_preview` to an image of the first page. Replace the image or remove `resume_preview` whenever you replace the PDF.

MathJax is enabled site-wide. Use LaTeX math blocks for equations, fenced Markdown code blocks with a language name for syntax highlighting, and descriptive alt text for diagrams stored under `assets/img/`. For in-page TikZ diagrams, set `tikzjax: true` in front matter. Reports can go in `assets/pdf/`. For local assets use Jekyll’s `relative_url` filter, for example `[Technical report]({{ '/assets/pdf/report.pdf' | relative_url }})`.

Before committing content or assets, verify that courses, project results, and citations are accurate and that reports, code, and research are approved for public release. Keep confidential research and employer material out of the repository.

## Publish on GitHub Pages

The site is configured for `https://joshuaa-smith.github.io`, with an empty `baseurl`. In the repository’s **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**. The [Deploy site workflow](.github/workflows/deploy.yml) builds on pull requests and publishes from the default branch. After pushing the changes to `main`, check the workflow run and open the Pages URL. You can also run **Deploy site** manually from the default branch. [GitHub Pages publishing documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow).

Theme maintenance information is available in the [upstream al-folio documentation](docs/README.md). Site styling lives in [`_sass/_portfolio.scss`](_sass/_portfolio.scss) and is loaded by the site’s `assets/css/main.scss` override.
