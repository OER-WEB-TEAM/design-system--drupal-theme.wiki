Now let's take a detailed look at the working structure of our NIHOD Design System theme for Drupal.

## Dependencies
- [Bootstrap 5](https://www.drupal.org/project/bootstrap5)
<br>

## Installation
:heavy_exclamation_mark: Disambiguation :heavy_exclamation_mark: - This is not the installation procedure for using our Design System on your site. For that, see our [documentation website](https://styleguide.od.nih.gov/quick-setup). These step describe how to contribute to the development project.

- First download and install Bootstrap theme on a fresh Drupal website.
- Git-Clone or download the [main development branch](https://github.com/OER-WEB-TEAM/design-system--drupal-theme) of the NIHOD theme, into your Drupal website's themes folder.
- Install the theme and set as default.
<br>

## Development Pipeline

### Issues
Development progress is split into separated tasks outlined in the [issues list](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/issues). Each issue should contain:
* Detailed explanation of task
* List of contributors
* Which milestone the issue is assigned to
* Which project the issue belongs to

### Milestones
Issues are organized into [milestones](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/milestones). Each milestone is intended for a specific release of the NIHOD theme. Once all the issues in the milestone are completed, a new version of the software can be released. Milestones names must start with the intended release version number, this will guarantee a chronological development effort.

### Issue Tracker
A general overview of the project lifecycle can be found under the [Issue Tracker](https://github.com/orgs/OER-WEB-TEAM/projects/3). The default view is grouped by milestones so that the progress is displayed in a chronological order.
<br><br>

## Release Process
When every issue in a milestone are completed, a new release can be created. When drafting a new release it is important to:
* Create a new tag with a version number, in the form `x.x.x`. It should directly follow the latest release number.
* The release title must be in the form `NIHOD{major version number} - {tag version}`. E.g.: `NIHOD5 - 1.2.3`.
* In the description outline and reference all the issues addressed in the milestone for that release. (You can edit a previous release to copy/paste the template).

### CD/CI Pipeline
When a new release is published, a couple of [GitHub actions](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/actions) will kick-in automatically:
* Release | Add Assets
* Release | API feed JSON to XML converter

