## Designating a public release

Current project convention is that no particular version number is planned ahead.
Instead, when the changes are pushed to master branch, an effort is made to keep the branch in semi-releasable state. This means, all changes should be self-sufficient in terms of implementation and already work on their own, regardless whether these changes complete a certain feature, or only part of it.

The time of the next release may be determined by two reasons:
* There is already an abundance of changes that could be interesting for end-user (new functionality, bug fixes, improvements);
* A notable amount of time has passed and there are *any* notable changes; the period of time can be predetermined (e.g. 4-6 months).

**NOTE:** code cleaning and refactoring might only influence the release decision when it noticeably improves the program performance.

## Release preparation procedure

1. Determine the version number for this release.
2. Fork the release branch to work on finalizing the release.
3. Adjust named constants in the code for the chosen version number.
4. Make a beta release for public testing and gathering opinions.
5. Apply fixes and minor improvements to reach a stable and usable program state.
6. When ready, make final release.

### Determining the version number

The new version number is determined depending on the quality and quantity of changes this new version contains. There is no strict formula here, but in general, if there are major features that add absolutely new functionality, then it is considered a "major" release, and the version should be equal to a previous public release version with major (second) number incremented, and minor (third) and build (fourth) numbers reset, for example:

> 3.4.5.10 -> 3.5.0.0

If there are only minor changes, or just fixes, then the version is considered a "minor" release, and the version number should be equal to a previous release version with minor (third) number incremented, and build (fourth) number reset, for example:

> 3.4.5.10 -> 3.4.6.0

**IMPORTANT:** if the new minor version was already in use during the development, serving to indicate WIP builds, and it was decided that the upcoming public release is going to be a minor one, then **the same minor version is kept** and only *the build number is incremented* once more to distinct the first public beta release from the latest development build, for example:

> 3.4.5.10 (alpha) -> 3.4.5.11 (beta 1)

### Forking the release branch

As soon as the dev team decided it is time to prepare a public release, a branch is forked from the top of the master branch. By convention the branch should be named **"release-X.X.X"** (where X.X.X are the first three version numbers).

From that moment on all fixes and last improvements related to the release should be done in that branch.
The further development, unrelated to this release, can be continued in the master branch at the same time.

In the end, the release-X.X.X branch should be merged back into master, carrying over the released state, where applicable. Of course it is allowed to merge it to master several times if release preparations took longer than expected and you want to have those fixes in master immediately.

**IMPORANT NOTE:** release branch should **NOT** be deleted. It should be kept to apply patches on it if such a need arises.

### Adjusting version-related constants in the code

There are a number of constants in the Editor and the Engine code that may have connection to the release version in their names, such as those that define data format variant, script API version, etc.
If added/altered during the development process, they may keep the WIP version number in their names. If the determined version number is different from the one used during development, then those constants may end up referencing a version that was never officially released.

This is not necessarily essential for all of them, but it is still recommended to adjust their names to match the actually released version if possible.

The most important case is ScriptAPIVersion enumeration in the Editor, that determines available options for the "Script API level" and "compatibility level" game properties. If an incorrect WIP version number will be left there, it may confuse end-users and probably cause buggy behavior.
Along with this enumeration, the following related macros also must be checked in the built-in script header in the Editor:

* SCRIPT_API_vXXX
* SCRIPT_COMPAT_vXXX
* STRICT_IN_vXXX

where XXX is the number of the WIP version you had during development.

After doing so you should also adjust AGS.Types.Settings.DEFAULT_SCRIPT_API constant, setting it equal to the latest API version.

### Marking beta and release candidates

There are two things you can do to emphasize the beta state of the released build.

1. In the Editor set AGS.Types.Version.IS_BETA_VERSION variable to 'true' (do not forget to change it back to 'false' for the final relase).
2. In the version.json script (in the repository root) assign the "versionSp" string to something around the lines of "Beta", "RC", and so on - this will add the same tag to the Editor installer and the distribution packages.

### Final release checklist

1. Update the brief release information in the Editor (**WelcomePane.cs**). This is important for major releases, you can skip this for minor releases.
2. Update **Changes.txt** using the Git history. The usual convention is to not mention internal changes, invisible to the end-user.
3. Update **Credits.txt** with new contributor names (if any).
4. Update **OPTIONS.md** if there were any changes to game config/command line parameters.
5. Update the **Manual**:
  * New Script API and other articles related to new features
  * If it is a major release and/or has important changes, write "Upgrading to XXX" article (see existing ones for example)
  * Synchronize developer/contributors list in "Credits" article with Credits.txt
  * If using new non-code material from other contributors (game templates, icons, libraries etc) add them to the "Credits" article
6. Double-check that **IS_BETA_VERSION** in AGS.Types.Version class of the Editor is "false".
7. Do not forget to **increase the build (fourth) number in the version** one last time.
8. Create a **new git tag** at the last commit belonging to this version development (e.g. "v3.4.5.12") and **mark it as "release"** on GitHub page.
9. **Merge release branch to master**. Do **NOT** delete release branch.