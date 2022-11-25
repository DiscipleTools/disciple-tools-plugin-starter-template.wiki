## Plugin/Theme maintainer

The [Disciple tools translation service ( powered by weblate )](https://translate.disciple.tools) allows your plugin/theme to become part of a continuous localisation cycle whereby as you release your plugin/theme, weblate will pull the translation changes and notify translators of the new strings to be translated. Once they are translated they will become part of a pull request back into your repository so that you can benefit from a quicker smoother translation process.

```mermaid
flowchart TD
Developers:::green --1. create release by pushing e.g. 1.2.3 tag--> R([Repository])
R -. 2. Update translations .-> R
R --3. Pull--> W([Weblate])
W --4. Notifies-->T[Translators]:::green
T --5. Translate--> W
W --6. Push--> R
classDef green fill:#144C3E, color:#FFF
```

Weblate allows Disciple.Tools to organise itself better with regards to coordinating translators across all projects and repositories as well as allowing quicker translation by making use of machine translation and existing translations across all projects.

In order to opt in your plugin/theme to benefit from the continuous localisation provided by the [Disciple tools translation service ( powered by weblate )](https://translate.disciple.tools) you will need to follow the following steps.

1. Copy the translations.yml workflow from [the starter plugin](https://github.com/DiscipleTools/disciple-tools-plugin-starter-template) into your plugin/theme under .github/workfrows/translations.yml if it's not already there. And copy the languages/terms_to_exclude.pot file too.
2. Edit the translations.yml and update the `wp i18n` command if needed.
4. Create a webhook on the repository, to fire when a push is made, with the url: `https://translate.disciple.tools/hooks/github`
	1. Go to repository settings e.g. https://github.com/squigglybob/disciple-tools-prayer-campaigns/settings
	2. click on webhooks
	3. add new webhook with the url https://translate.disciple.tools/hooks/github ( You can use the default options other than the url )
6. Send the following details to the weblate admin so that they can add your repository to the translation software using this: [Webform](https://disciple.tools/wp-content/plugins/disciple-tools-webform/public/form.php?token=49280784db53317dc35b343fa2bac030)
	* name of the plugin/theme
	* https url of your repository
	* the name of your master branch ( if not master, e.g. main )
	* location of your .pot file

The .pot file in your languages directory will be updated by the translations workflow when a release of your plugin is made (unless you modified the workflow to run on a different trigger)

( A new release is triggered when a new `*.*` tag is pushed to the repo )

When the .pot file changes in the master branch, the webhook will notify weblate to pull the new translation changes from this release

Once they are translated in weblate, they will go into a PR that you can merge back into master when you are ready.

You can then either merge them in and create a point release with the translations merged in or just merge them in for the next release that you have planned.

## Weblate admin

Add new component to weblate with the details given for the repository.

**Version Control System**: Github Pull Request

**Source Code repository**: repo https url

**Repository branch**: master (or the branch given by the plugin maintainer)

Leave the push url and branch empty, so that weblate will create a PR from a fork that it will make.

Once weblate has successfully connected to the repo:
Make sure that the mask is correct for where the translation files need to go.
Double check that the "Template for new translations" points to the correct location of the .pot
Make any other changes necessary.

After weblate has added the component:
Add any Add-ons needed for this component

Required
1. Generate .mo files
2. Update .po files to match .pot files
3. Squash Git commits

Optional
1. Automatic Translation
	1. Add Weblate translation memory
	2. Add google translate

### Things already done to make the fork and PRs work

* The discipletoolsbot username and personal access token ( created at https://github.com/settings/tokens ) have been added to the env variables in the weblate docker container
* The weblate ssh key has been added  to the discipletoolsbot ssh keys at https://github.com/settings/keys