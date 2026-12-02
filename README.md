# Jakob Weber’s academic website

Open `index.html` in a browser to preview the site. The page uses plain HTML and CSS and has no build step.

## Updating the page

- Edit the bio and contact information in `index.html`. Keep the email address and its `mailto:` link in sync.
- The portrait is stored at `assets/jakob-weber.jpg`. To swap it, replace the file or update the image path and dimensions in `index.html`. Store your PDFs in the same `assets` folder.
- Copy an entire `article` inside the matching research group to add an entry. Delete optional coauthor or description paragraphs when they do not apply. For publications, add a research group above Working Papers using the same structure and a unique heading ID.
- When a paper PDF is ready, replace its pending text with a relative link such as `<a href="assets/working-paper.pdf">Paper PDF</a>`. To update the CV, replace `assets/jakob-weber-cv.pdf`.
- Change the palette and font stacks at the top of `styles.css`.

## GitHub Pages

Copy the contents of this folder, including `.nojekyll`, to the root of your GitHub Pages repository. In the repository’s **Settings → Pages**, choose **Deploy from a branch** and select the branch and **/ (root)** as the source.
