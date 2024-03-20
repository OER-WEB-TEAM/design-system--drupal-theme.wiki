Now let's take a detailed look at the working structure of our NIHOD Design System theme for Drupal.

:heavy_exclamation_mark: Disambiguation :heavy_exclamation_mark: - This documentation page doesn't cover the procedure for using our Design System on your site, for that, see our [documentation website](https://styleguide.od.nih.gov/quick-setup). 
These step describe how to contribute to the development project.
<br><br>

## Dependencies
- [Bootstrap 5](https://www.drupal.org/project/bootstrap5)
<br>

## Installation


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
A general overview of the project lifecycle can be found under the [Issue Tracker](https://github.com/orgs/OER-WEB-TEAM/projects/3). The default view is grouped by milestones so that the progress is displayed in a chronological order. The issue tracker is meant for Project Administrators to have a glimpse to all parts and resources involved in the project.
<br><br><br>

## Release Process
When all issues in a milestone are completed, a new release can be created. Before drafting a new release, make sure to update the [theme.info.yml](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/blob/5.x.x/nihod5.info.yml) with the intended release number. When this is done, you can draft a new release:
* Create a new tag with a version number, in the form `x.x.x`. It should directly follow the latest release number.
* The release title must be in the form `NIHOD{major version number} - {tag version}`. E.g.: `NIHOD5 - 1.2.3`.
* In the description outline and reference all the issues addressed in the milestone for that release. (You can edit a previous release to copy/paste the template).

### CD/CI
When a new release is published, a couple of workflows in [GitHub actions](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/actions) will kick-in automatically to complement the release with all that is necessary to push updated to all Drupal instances. How NIHOD communicated with Drupal is detailed in [this issue](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/issues/33).

### Workflow -- Release | Add Assets
This [workflow](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/blob/5.x.x/.github/workflows/release-addassets.yml) creates deployable binaries suitable for Drupal updates. Pseudocode:
1. Triggers on a published release event
1. Deploys Virtual Machine with Ubuntu OS
1. Checks-out repository on VM
1. Packages up repository files into a .zip file
1. Packages up repository files into a .gzip file (with extension .tar.gz)
1. Adds files to current release
1. Destroy VM

### Workflow -- Release | API feed JSON to XML converter
This [workflow](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/blob/5.x.x/.github/workflows/release-json2xml_v5.yml) converts the JSON /releases api response into XML format suitable for Drupal update checker. Pseudocode:
1. Triggers on `Release | Add Assets` workflow completion
1. Deploys Virtual Machine with Ubuntu OS
1. Checks-out repository on VM
1. Set up Python on VM
1. Runs a python script: [json2xml.py](https://github.com/OER-WEB-TEAM/design-system--drupal-theme/blob/5.x.x/.github/releases-feed/nihod5/json2xml.py) that converts the GitHub release feed into XML format needed for Drupal projects. This XML file is stored in the repository
1. Commit/Push changes to XML file
1. Destroy VM



