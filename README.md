# Miguel's Quarto website

Before publishing:
1. Replace images/profile.jpg with your photo (keep the same file name).
2. Run `quarto render`. The site builds into the /docs folder.

Publish on GitHub Pages:
1. Create a public repo on github.com (for example, `miguel-website`) and upload every file in this folder, including /docs.
2. Go to Settings > Pages and set Source to "Deploy from a branch", Branch `main`, folder `/docs`, then Save.
3. Your link will be https://YOUR-GITHUB-USERNAME.github.io/miguel-website/

Or publish on Posit Connect Cloud:
Push the repo to GitHub, sign in at connect.posit.cloud, then choose Publish > Quarto and pick the repo, branch `main`, and `_quarto.yml`.
