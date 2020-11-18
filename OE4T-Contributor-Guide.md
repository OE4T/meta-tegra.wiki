# Work In Progress

Thank you for contributing to the OE4T project!  Your contributions are greatly appreciated!

# Submitting Issues

Use the Issues tab in [meta-tegra](https://github.com/OE4T/meta-tegra/issues) for issues specific to the meta-tegra layer.
For general build issues or questions about getting started with your build setup please use the issues tab on [tegra-demo-distro](https://github.com/OE4T/tegra-demo-distro).

# Submitting Code Changes
The OE4T project repositories follow the [OpenEmbedded Guidelines](https://www.openembedded.org/wiki/Commit_Patch_Message_Guidelines#Patch_Headers_and_Commit_Messages) so please review these when proposing your Pull Request.  A few highlights and additional requirements:
* Please submit issues or pull requests through the github pull request feature for the associated repository.
* Merge Markers are strictly not allowed, please rebase or squash your changes onto your target branch.  Rebase is preferred.
* Group commits based on their functionality and components changed.  For the first line, use something like `component: Short Summary` to describe your change where `component` refers to a specific software component being changed.
* Use signoff with your commits, either using `git commit -s` or `git commit -S` or a pre-commit hook like the one setup with [this script](https://github.com/OE4T/tegra-demo-distro/blob/master/scripts-setup/setup-git-hooks) to add a "Signed-off-by" comment to each of your commits.  This confirms your acknowledgement that your changes are licensed MIT in accordance with the meta-tegra project license.

# Submitting Documentation Changes
Wikis are enabled on meta-tegra as well as [tegra-demo-distro](https://github.com/OE4T/tegra-demo-distro) projects, see the github "Wiki" project tab.  Please make appropriate changes to pages as needed, adding an edit message to describe your change.