Refreshing my asa55.github.io personal site.

Steps:
- Cloned repo locally
- Deleted all files, committed to new local branch
- `npm create vite@latest vite-react-app --template react-ts`
  - Selected React, TypeScript + SWC (Speedy Web Compiler, 20x faster than Babel allegedly)
- run `npm install` && `npm run dev` to verify the template is working
- Created ~CODEOWNERS~ file, .github folder (readme inside), ~LICENSE~ file
- Added branch protection rules requiring PRs into main (mainly to enforce I follow the workflow my pipelines will expect)
- Got the CI/CD pipelines to a point I was happy with