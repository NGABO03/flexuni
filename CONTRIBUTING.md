# Contributing to FlexUni

Thank you for your interest in improving FlexUni. Contributions from students, educators, developers and university communities are welcome.

FlexUni is an evolving, multi-university student ecosystem built with Expo, React Native, TypeScript and Supabase. Its goal is to make university study, opportunities, marketplace activity, community and campus life easier to manage.

## Before you start

- Read the project overview and setup instructions in [README.md](README.md).
- Check existing issues and pull requests to avoid duplicating work.
- For a large feature, architecture change or database change, open an issue first and describe the problem and proposed approach.
- For a small, clear bug fix or documentation improvement, you can submit a pull request directly.

## Local development

1. Install Node.js 22.13 or later and npm.
2. Clone the repository and enter the project directory.
3. Install dependencies with `npm install`.
4. Configure local environment variables using the instructions in the README. Never commit your own `.env` file, credentials, access tokens or service-role keys.
5. Start the development server with `npx expo start`.

If a setup step in the README cannot be completed because a referenced file or configuration is missing, please open an issue with the exact error and your environment details. Do not publish secrets or private student information in an issue.

## How to contribute

1. Create a focused branch from the default branch. Suggested names:
   - `fix/short-description`
   - `feature/short-description`
   - `docs/short-description`
2. Make a small, purposeful change. Avoid mixing unrelated changes in one pull request.
3. Follow the existing TypeScript and project conventions.
4. Run the checks relevant to your change. The repository defines `npm run typecheck`; run it when dependencies are installed. If you cannot run a check, state that clearly in your pull request.
5. Commit your changes with a clear message, for example: `Fix university search empty state`.
6. Push your branch and open a pull request against the default branch.

## Pull request checklist

Before requesting review, make sure that:

- [ ] The pull request explains the problem and the solution.
- [ ] The change is focused and includes any relevant issue reference.
- [ ] The app's existing behaviour is preserved unless the change intentionally updates it.
- [ ] TypeScript checks or other relevant tests have been run, with results reported.
- [ ] Screenshots or a short recording are included for visible UI changes where useful.
- [ ] No secrets, personal data, generated credentials or unnecessary large files are included.
- [ ] Database or environment changes are documented, including any required migration or setup steps.

## Security and privacy

FlexUni may handle sensitive university-related information. Never commit real student records, passwords, API keys, private tokens, production database credentials or other confidential information. Use synthetic example data in tests and screenshots. If you discover a security vulnerability, do not publish exploit details in a public issue; contact the repository maintainer privately through GitHub.

## Respectful collaboration

Be constructive and respectful in issues, reviews and discussions. Explain disagreements with technical reasons, welcome beginner contributors, and focus feedback on the work rather than the person.

## Questions

If you are unsure where to begin, open an issue describing what you would like to work on. You can also look for small documentation, accessibility, testing and bug-fix improvements.

By contributing, you agree that your contributions are submitted under the repository's MIT License.
