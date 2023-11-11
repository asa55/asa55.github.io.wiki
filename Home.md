Refreshing my asa55.github.io personal site.

Here are some things I intend to accomplish:

- [x] Ensure 0 dependency vulnerabilities by enabling Dependabot
- [x] Prevent unintentional manual commits to main by enabling branch protection rules
- [x] Leverage frontend frameworks by using React
- [x] Leverage task runners by using NPM scripts
- [x] Leverage advanced JS features by using Typescript
- [x] Leverage module bundlers by using Vite
- [x] Use rpm run dev (just `vite`) for local development with hot reload
- [x] Automate CI/CD by using GitHub Actions
- [x] Unit test by using vitest
- [x] E2E test by using Playwright
- [x] Protect repository secrets by using GitHub Secrets
- [x] Ensure 0 vulnerabilities by enabling CodeQL code scanning
- [x] Leverage CSS Framework by using Bulma
- [ ] ~Use GitHub CodeSpaces~
- [ ] ~Enable local development in a containerized environment~

Steps:
- Cloned repo locally
- Deleted all files, committed to new local branch
- `npm create vite@latest vite-react-app --template react-ts`
  - Selected React, TypeScript + SWC (Speedy Web Compiler, 20x faster than Babel allegedly)
- run `npm install` && `npm run dev` to verify the template is working
- Created ~CODEOWNERS~ file, .github folder (readme inside), ~LICENSE~ file
- Added branch protection rules requiring PRs into main (mainly to enforce I follow the workflow my pipelines will expect)
- Got the CI/CD pipelines to a point I was happy with