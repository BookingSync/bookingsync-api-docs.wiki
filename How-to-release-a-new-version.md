# Preparation

### SemVer
Get to know with [semver.org](semver.org) to be sure which version you want to release.

**Cheatsheet:**
```
1. MAJOR version when you make incompatible API changes,
2. MINOR version when you add functionality in a backward-compatible manner, and
3. PATCH version when you make backward-compatible bug fixes.

Additional labels for pre-release and build metadata are available as extensions to the MAJOR.MINOR.PATCH format.
```

### Github Changelog Generator

To generate a changelog you need to install [github_changelog_generator](https://github.com/skywinder/github-changelog-generator/) by typing a command:
```
gem install github_changelog_generator
```

Now, you have to generate and add your github token to your globals: 

> [https://github.com/skywinder/github-changelog-generator/#github-token](https://github.com/skywinder/github-changelog-generator/#github-token)

...and **Voila!**
You can generate a changelog for every repository using:
```
github_changelog_generator --token GITHUB_TOKEN -u BookingSync -p bookingsync-api-docs
```

### Up to date
`checkout` to `master` branch and ensure, you fetched the latest changes from it.

# Release new version
### 1. Bump changelog version
Go to `.github_changelog_generator` file and replace the `future-release` value with the version number you want to release according to `SemVer`.

![](https://i.imgur.com/ALoclO5.png)

### 2. Generate changelog
Run `github_changelog_generator` command.

### 3. Commit&Push
Commit those changes with a message in the format: `v3.6.0`.
Push the commit to the `origin/master`.

### 4. New release
Go to [new release page](https://github.com/BookingSync/bookingsync-api-docs/releases/new) and fulfill the form with:
- the version number (**WARNING! version tag has to contain `v` as prefix**), eg. `v3.6.0`
- release name
- newly generated version changelog from `CHANGELOG.md` file. (just the one related to this version)
![](https://i.imgur.com/F1xVKLW.png)

After submiting the form run `bundle exec rake publish` in terminal, in order to publish new changes

# Useful resources
SemVer site: http://semver.org

Github Changelog Generator: https://github.com/skywinder/github-changelog-generator

Release subscription link: https://github.com/BookingSync/bookingsync-api-docs/releases.atom

Github Release instruction: https://help.github.com/articles/creating-releases/