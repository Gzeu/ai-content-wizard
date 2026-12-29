# Note de release — Gzeu/ai-content-wizard

Bump sugerat din mesajele de commit: **patch** (major = schimbări incompatibile, minor = funcționalități noi, patch = corecții).
Tag sugerat: verifică local cu `git tag --sort=-v:refname | head -5` și alege următoarea versiune; dacă e primul release, începe cu v1.0.0.

## 🐛 Corecții
- update tests to match actual AIProvider implementation
- update tests to work with singleton AIProvider instance
- update test setup to properly initialize mocha hooks
- update test setup to use Mocha instead of Jest
- use npx to run cross-env in test scripts
- update CI workflow to install dev dependencies
- update test configuration and environment handling

## 📚 Documentație
- add cleanup script and instructions for project reset

## 🔧 Altele
- Update package dependencies
- remove unused inquirer import from cli.js
- add ESLint configuration for code quality
- add package-lock.json for reproducible builds
- set up semantic-release and automated deployment
- add GitHub Actions workflow for CI/CD
- prepare for initial release

