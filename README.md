# TIPS Project Website

This repository hosts the static site for **TIPS: Turn-level Information-Potential Reward Shaping for Search-Augmented LLMs**.  
The live deployment is served through GitHub Pages from the `/tips` route (the repository root simply redirects there).  
Supporting paper sources and figures live under `paper/`.

# Website License
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.

## Deployment

The site deploys through GitHub Pages using the workflow in `.github/workflows/pages.yml`. Every push to `main` (or a manual run of that workflow) packages the static files with `rsync`, uploads them as a Pages artifact, and publishes them with `actions/deploy-pages`.

After pushing the workflow for the first time, visit *Settings → Pages* in the GitHub UI and confirm **Source** is set to **GitHub Actions**. On the first successful run, GitHub will provision the `github-pages` environment and expose the live URL via the workflow summary.

If you use a custom domain, configure the DNS records in GitHub Pages settings and commit a `CNAME` file at the repository root containing the domain name.
