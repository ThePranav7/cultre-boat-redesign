# Cultre Boat — responsive website redesign

A static, deployment-ready redesign of two existing Cultre Boat pages: **Design** and **PR & influence**. It keeps the studio’s strategy, design and public-relations focus while giving each page a distinct editorial layout.

## Pages and interactions

- index.html — Design page with process, concept work, service accordions and inquiry section.
- pr.html — PR & influence page with campaign concepts and a distinct story-led layout.
- Responsive desktop, tablet and mobile styles.
- Mobile menu toggle, concept filters, expandable service rows and prefilled email inquiry links.
- Original local SVG illustrations; no build step or JavaScript libraries.
- The inquiry form uses mailto and does not store submissions.

## Preview

Open index.html directly in a browser. The Design and PR & influence links move between the two page redesigns.

## Live links

- Design page: https://cultre-boat-redesign-chi.vercel.app/
- PR & influence page: https://cultre-boat-redesign-chi.vercel.app/pr
- Source repository: https://github.com/ThePranav7/cultre-boat-redesign

## Deploy

The project is static. Vercel publishes the Design page at the project root and the PR page at the distinct clean URL ending in /pr.

### Vercel

1. Import the GitHub repository in Vercel and set the project root to this folder, or run the Vercel CLI from this folder.
2. Choose Other as the framework. Leave the build command empty and set the output directory to the project root.
3. Deploy to production. The two page URLs use the same Vercel domain but different paths: / and /pr.

### Netlify

1. Drag this folder into Netlify Drop, or connect its GitHub repository.
2. Leave the build command blank and set the publish directory to the project root.
3. Deploy.

### GitHub Pages

1. Put these files at the root of a GitHub repository and push the repository.
2. In the repository settings, choose Pages and deploy from the main branch and root folder.
3. Wait for GitHub Pages to publish the site and copy the generated link.

The GitHub repository is connected to Vercel. Production deployments are published from the main branch.

