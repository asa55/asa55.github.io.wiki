Refreshing my asa55.github.io personal site.

In the past I've used GH's Jekyll static site gen, especially with the `just-the-docs` theme, which is awesome and a timesaver. I've also built sites the hard and archaic way with vanilla HTML/CSS/JS. It gets the job done and isn't as bad as it sounds for small personal projects. I found that maxing out the performance in all categories as measured by Lighthouse was straightforward. PWA compatibility (and tested) page load, a11y, it was great. For the scale I'm working this on and what I'm trying to accomplish, honestly I'd recommend this approach for folks to try. Of course when you want to start adding advanced features especially server-side, it makes no sense to try and roll your own custom solutions. Very bright people poured themselves into making advanced features well-architected and available. Now the scope of what I'm trying to accomplish has not changed, but I've been in enterprise IT as a DevOps engineer long enough to embrace the utility of this whole-heartedly.

That said, while not a whole lot of what I'm going to impose on myself is completely necessary for what I'm trying to accomplish in this specific codebase, it's what I desire. Here are things I intend to accomplish:

- [x] Use Dependabot
- [x] Use branch protection rules to prevent commits directly to main
- [x] Use a frontend framework (React)
- [x] Use NPM scripts as task runner
- [x] Don't use Babel for transpiling, just use Typescript for access to advanced JS features
- [x] Use Vite (or esbuild) for module bundling
- [x] Use GitHub Actions for a fully automated CI/CD pipeline (CI on branch commit, Continuous Delivery on merge to main, Continuous Deployment on release)
- [x] For unit tests, use vitest
- [x] Use an E2E testing framework (Playwright)
- [x] Use GitHub Secrets (PAT is needed for "delivery" phase. Delivers on main, on release, deploy to new branch, then manually set pages to point to new branch. Or can I make this point automatically, and rollback would be point to last release branch manually?)
- [ ] ~Use GitHub CodeSpaces~
- [ ] Use GitHub Advanced Security
- [ ] ~Enable local development in a containerized environment~
- [ ] Setup CD properly (maybe a long-running branch that commits release artifact to docs folder, this keeps main as the source of truth without automated changes to source on main)

Steps:
- Cloned repo locally
- Deleted all files, committed to new local branch
- `npm create vite@latest vite-react-app --template react-ts`
  - Selected React, TypeScript + SWC (Speedy Web Compiler, 20x faster than Babel allegedly)
- cd into vite-react-app and run `npm install` && `npm run dev` to verify the template is working
- Created CODEOWNERS file, .github folder (readme inside), LICENSE file
- Added branch protection rules requiring PRs into main (mainly to enforce I follow the workflow my pipelines will expect)