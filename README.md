# sachin2967.github.io

Personal portfolio site for Sachin Yadav: data science, ML engineering and LLM applications.

Live at https://sachinyadav.me/

Plain static HTML and CSS with no build step. Edit `index.html` and `style.css`, then push to `main`.

## Custom domain

1. Claim a domain (for example through the GitHub Student Developer Pack).
2. Add a `CNAME` file at the repo root containing the domain, e.g. `sachinyadav.me`.
3. At the registrar, add DNS records:
   - Apex domain: `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: `CNAME` to `sachin2967.github.io`
4. Open **Pages** in the repository settings, set the custom domain, and enable **Enforce HTTPS**.
