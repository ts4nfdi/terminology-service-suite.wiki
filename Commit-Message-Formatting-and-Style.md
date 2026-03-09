**Note:** There is a commit message template named **.gitmessage** inside this repo which you can use as your template locally by running:

    git config --local commit.template .gitmessage


This project uses [Semantic Release](https://semantic-release.gitbook.io/semantic-release/), i.e. the CI/CD pipeline
analyzes the commit messages and automatically performs a release depending on the format. 
Release notes are automatically created from commit messages. Therefore, please format your commit messages according to the [Angular Commit Message Conventions](https://github.com/angular/angular/blob/main/CONTRIBUTING.md#-commit-message-format)

In short:

**Commit message header** (mandatory): `<type>(<scope>): <short summary>`

- Commit Type: build|ci|docs|feat|fix|perf|refactor|test
- Scope (otpional): e.g. widget type (autocomplete, hierarchy, dataContent)
- Summary: in present tense. Not capitalized. No period at the end.

**Commit message body**: motivation for the change

**Commit message footer**: information about breaking changes, deprecations, references to GitHub issues

| Release type  | Commit message |
| ------------- | ------------- |
| Fix release  | fix(autocomplete): fix something   |
| Feature relese  | feat(autocomplete): add suggest function  |
| Breaking change  | feat(autocomplete): parameter removed <br> <br> BREAKING CHANGE: The parameter has been removed |

(Note that the BREAKING CHANGE:  token must be in the footer of the commit - capital letters )

**HINT**: Parameter renaming is a BREAKING CHANGE! Type changes of parameter functions are BREAKING CHANGES!

**HINT 2**: Don't use Emoji in commit messages (e.g. :bug:), because it breaks semantic versioning!

**HINT 3**: Use upper case and lower case letters accordingly - _Fix: something_ will not trigger a release

### Styling
Use prettier and ESLint! Prettier runs automatically before committing, and any changes made by Prettier must be committed in a second commit afterwards.

### Naming Conventions
https://conventional-branch.github.io/