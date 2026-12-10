# Rachel Bowden — TESOL Teaching Portfolio

This folder is a complete static website. Open `index.html` to start. The site uses HTML and CSS only; no build step, account, or server is needed to preview it locally.

## Site files

```text
index.html
about.html
teaching-philosophy.html
resume.html
syllabus-calendar.html
lesson-plans.html
teaching-video.html
materials.html
contact.html
styles.css
assets/images/rachel-bowden-portrait.jpg
assets/documents/rachel-bowden-resume.pdf
assets/documents/byu-undergraduate-tesol-certificate.pdf
```

## Materials audit and editorial choices

### Received and used

- October 17, 2026 résumé: source for education, positions, experience, research, and contact email. The downloadable résumé is a newly prepared phone-free summary; the original was not copied to the website.
- Teaching Philosophy document: source for the HTML philosophy, which was copyedited and organized into sections while preserving its personal faith perspective.
- BYU Undergraduate TESOL Certificate: summarized in HTML and included as a scanned PDF download. The HTML summary is the accessible alternative for the image-only PDF.
- Mandarin OPI certificate: Advanced Low rating summarized in HTML. The original certificate was excluded because it contains a verification number.
- Unofficial transcript: used to confirm the BA date and current MA coursework. It was not published because it contains a student ID, birth date, and grades.
- Professional portrait: used on the Home and About pages with descriptive alternative text. Image metadata was removed from the website copy.
- Prior résumé versions, recommendations, and evaluations: consulted to cross-check experience and understand teaching practice; not published.

### Missing materials — marked “Coming soon”

- Shareable syllabus and matching course calendar — `syllabus-calendar.html`.
- Shareable lesson plan — `lesson-plans.html`.
- Teaching video or approved link, plus captions or transcript — `teaching-video.html`.
- Shareable handouts, assessments, or activities — `materials.html`.

Rachel requested that missing documents be left as “Coming soon.” No sample lesson content, syllabus dates, or video details were invented.

### Intentionally omitted for privacy or access

- Two classroom group photos: identifiable learners are pictured, and permission to display them is unknown.
- Student evaluations and quoted student comments: not published without a separate privacy review and consent where needed.
- Original transcripts, recommendations, older résumés, and the scanned OPI certificate: may disclose grades, IDs, reference contacts, personal phone numbers, or verification details.

## Replacement checklist

The website has no bracketed placeholders. These exact “Coming soon” items need future content:

| Text | File and location | Replace with |
| --- | --- | --- |
| `Coming soon` | `syllabus-calendar.html`, main section | A shareable sample syllabus and related course or unit calendar. |
| `Coming soon` | `lesson-plans.html`, main section | At least one lesson plan with objectives, sequence, scaffolds, assessment, and reflection. |
| `Coming soon` | `teaching-video.html`, main section | An approved captioned teaching video or demonstration, with context and transcript. |
| `Coming soon` | `materials.html`, Classroom artifacts entry | Shareable teaching handouts, assessments, or activities with purpose and learner level. |

The Home page also labels the Lesson Plans link “Coming soon”; update that label when a lesson plan is added.

## Local preview

1. Download or copy this entire folder. Keep the file names and `assets/` subfolders together.
2. Double-click `index.html`. It should open in your browser with the portrait, teal navigation, and styled layout.
3. Visit every navigation link. If a page appears unstyled or an image is missing, verify that `styles.css` and the `assets/` folder are beside `index.html` and that letter capitalization matches.
4. Try the site at a narrow browser width, enlarge text, use Tab and Shift+Tab to move through links, and check that the focus outline remains visible.

## Privacy and accessibility review before sharing publicly

- Confirm that the email address on `contact.html` is the address you want to publish.
- Review the personal faith paragraph on `teaching-philosophy.html` for the audience you plan to share with.
- Keep classroom photos and learner information off the public website unless permission is documented.
- The certificate PDF is a scan. Its accessible HTML equivalent is on `materials.html`. The résumé PDF is provided for printing; the accessible HTML résumé is on `resume.html`.
- Confirm any future video has captions or a transcript, and review all future documents for student names, grades, IDs, and metadata before uploading.
- The site targets WCAG 2.2 AA. Automated checks cannot prove conformance; complete a screen reader review and test newly added content before sharing widely. See the [W3C WCAG 2.2 recommendation](https://www.w3.org/TR/WCAG22/).

## Publish with GitHub Pages (recommended for a public copy)

GitHub stores the website files in a repository, an online folder. GitHub Pages publishes them at a public web address. **The published website is public even if you usually work with private files.** Complete the privacy review above first. No build command is needed for this static site.

1. Create or sign in to a [GitHub account](https://github.com/).
2. Choose **New repository**. For a personal site, name it exactly `YOUR-USERNAME.github.io`; its address is normally `https://YOUR-USERNAME.github.io/`. For a project site, use a name such as `tesol-portfolio`; its address is normally `https://YOUR-USERNAME.github.io/tesol-portfolio/`.
3. With GitHub Free, choose a **public repository** for GitHub Pages. A private repository, where supported, does not by itself make the published website private.
4. In the new repository, choose **Add file → Upload files**. Upload the *contents* of this folder, including `index.html`, all other HTML files, `styles.css`, and the complete `assets/` folder. Preserve the folder structure.
5. Check the repository file list. `index.html` must be at the top level of the publishing source, not inside an extra nested folder. Enter a message such as “Add TESOL portfolio” and choose **Commit changes**. A commit is a saved version of the files.
6. Open **Settings → Pages**. In **Build and deployment**, choose **Deploy from a branch**, select `main`, select the root folder `/`, and save. See [GitHub’s current Pages instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) if labels differ.
7. Wait for deployment to finish. Return to **Settings → Pages** and choose **Visit site**, or open the displayed URL. The first deployment can take several minutes.
8. Test the live address as a visitor: every page, navigation link, image, stylesheet, and download. Repeat the narrow-width and keyboard checks at the live URL.

If uploading many files in the browser is awkward, [GitHub Desktop](https://desktop.github.com/) can copy the files into a cloned repository, commit them, and **Push origin**. Confirm the repository file tree and Pages settings afterward.

### Updating the site

Keep an editable local copy. Change the relevant file, check it locally, then upload the changed file to the same repository or commit and push it with GitHub Desktop. Wait for the new Pages deployment and refresh the live site. If the old version persists, try a hard refresh or private browser window, then check the latest commit and Pages deployment status.

### Common problems

- **404 or blank page:** Check that `index.html` is at the selected branch and folder root, then confirm deployment finished.
- **Missing styling:** Confirm `styles.css` was uploaded and that the exact capitalization matches the HTML link.
- **Missing images or downloads:** Confirm the `assets/images/` and `assets/documents/` files were uploaded with the same relative paths.
- **Works locally but not online:** Remove any computer-specific `file:///` paths. This site already uses relative links so it can work at either a personal or project address.
- **Changes do not appear:** Confirm the newest commit and deployment, then refresh without browser cache.

## Other hosts

- [Cloudflare Pages](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) supports a Git-connected static site and preview deployments. Create an account, choose **Workers & Pages → Create application → Pages**, connect the GitHub repository, set `main` as the production branch, leave the build command blank for this plain HTML site, and use the folder containing `index.html` as the output directory. Open the generated `*.pages.dev` address and test all pages and assets. Later GitHub pushes can deploy updates.
- [Vercel](https://vercel.com/docs/git) also supports Git-connected deployments and previews. Create an account, choose **New Project**, import the repository, confirm the root contains `index.html`, use a no-framework static configuration with no build command, and deploy. Test the generated address and future preview deployments before sharing. Later commits can create new deployments.

Both alternatives create public deployment URLs unless access protection is configured. GitHub Pages is the simplest default for this site. Choose Cloudflare Pages or Vercel if Git-connected previews or other platform features are useful.

## Requesting changes

You can ask for edits in ordinary language. For example: “Shorten the opening on the Home page,” “Add my new lesson plan with an HTML summary and PDF download,” or “Use a different accent color while keeping readable contrast.” Say which page or section you mean when possible; you do not need to edit HTML yourself.
