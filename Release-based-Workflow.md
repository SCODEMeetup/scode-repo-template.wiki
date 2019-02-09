## The GitHub flow

![github-flow](https://user-images.githubusercontent.com/6351798/48032310-63842400-e114-11e8-8db0-06dc0504dcb5.png)

The [GitHub Flow](https://guides.github.com/introduction/flow/) is a lightweight, branch-based workflow for projects with regular deployments.

Some projects may deploy more often, with continuous deployment. There might be a "release" every time there's a new commit on master.

But, some projects rely on a different structure for versions and releases.

## Versions

Versions are different iterations of updated software like operating systems, apps, or dependencies. Common examples are "Windows 8.1" to "Windows 10", or "macOS High Sierra" to "macOS Mojave".

Developers update code, and then run tests on the project for bugs. During that time, the developers might set up certain securities to protect from new code or bugs. Then, the tested code is ready for production. Teams version the code and release it for installation by end users.

## Create a beta release

Create a release for this repository on GitHub.

GitHub Releases point to a specific commit. Releases can include release notes in Markdown, and attached binaries.

Before using a release based workflow for a larger release, let's create a tag and release.

### :keyboard: Activity: Create a release for the current codebase

1. Go to the [**Releases** page] for this repository.
    - You can click the link above, or click the **Code** tab at the top of your repository. Then, find the navigation bar below the repository description, and click **0 releases**.
1. Click **Create a new release**.
1. In the field for _Tag version_, specify a number. In this case, use **v0.9**. Keep the _Target_ as **master**.
1. Give the release a title, like "First beta release". If you'd like, you could also give the release a short description.
1. Select the checkbox next to **This is a pre-release**, since it is representing a beta version.
1. Click **Publish release**

## Organizing Releases

Creating a release package on GitHub might be easy, but it's only a piece of the puzzle. Releases often involve prioritized bug fixes, feature releases, and assorted tasks. How do you make sure you're keeping track? What happens if you want to save the most exciting features for a larger update?

## Create a project board

On GitHub, let's keep track of several related issues with a GitHub project board.

### :keyboard: Activity: Create a project board

1. Navigate to the **Projects** tab of this repository.
1. Click **Create a project**.
1. Under **Project board name**, type "Release 1.0 tracker".
1. In the **Template** dropdown, select **Automated kanban**.
1. Click **Create project**.

> Note: After you create your project, you'll see that GitHub has created a few cards for you. You can keep these, or delete them.

## Adding to the project

Project boards have columns, and columns can contain cards. Cards can be existing issues or pull requests, or a stand-alone bit of Markdown text.

Throughout the course, you can keep track of the issues and pull requests by adding them as cards to the project board.

## Triage issues in a project

Add this issue to your new project board.

### :keyboard: Activity: Adding a project card

1. Return to your [project].
1. Above the project columns, click **Add cards**.
1. Drag the **Organizing a release** card to your recently added "In Progress" column.

## Release management

As you prepare for a future release, you'll need to organize more than the tasks and features. It's important to create a clear workflow for your team, and to make sure that the work remains organized.

There are several strategies for managing releases. Some teams might use long-lived branches, like `production`, `dev`, and `master`. Some teams use simple feature branches, releasing from the master branch.

No one strategy is better than another. We always recommend being intentional about branches and reducing long-lived branches whenever possible.

In this exercise, you'll use the `release-v1.0` branch to be your one long-lived branch per release version.

## Protected branches

Like the `master` branch, you can protect release branches. This means you can protect branches from force pushes or accidental deletion.

## Add a feature

Releases are usually made of many smaller changes.  This is a practice repository, but we will still make at least two feature adjustments.

## Add a new feature on the release branch

First, update the URL in your README.md.

Using the GitHub flow, make your update, and open a pull request with `release-v1.0` as your base branch.

### :keyboard: Activity: Update the README.md

1. Create a new branch and change the URL in the `README.md` to point to your own GitHub Pages site.
1. Open a pull request with `release-v1.0` as the `base` branch, and your new branch as `compare`.
1. Fill in the pull request template to describe your changes.
1. Add the pull request to the project board, using the **Projects** section on the right side of the pull request.

## Release branches and `master`

You should open a pull request between your release branch and master as early as possible. It might be open for a long time, and that's okay.  The pull request corresponds to the work in the project board.

The pull request description should:
- Include a brief description of the pull request
- Include a task list of expected features
- Propose a ship date

Release branches are long lived, and can have several pull requests for feature changes. This is a common practice, and allows you to continue to ship code quickly without blockers. This will give our release a more detailed history.

## Automating releases

When our release branch is ready to be merged, we have two more steps to take.

First, let's make sure that we're set up to document the version changes for the users.

## Install and configure a GitHub app

We'll be using the Release Drafter GitHub app to draft our release notes as pull requests are merged.

The Release Drafter updates releases, so it requires write access to this repository. When you install the app, you **don't need to add it to your entire GitHub account. Only install it on this repository.** [Release Drafter](https://github.com/apps/release-drafter) doesn't work just out of the box. If you use this in the future, you'll need to add `.github/release-drafter.yml` to your repository. We'll take care of adding this in a separate PR.

### :keyboard: Activity: Install the Release Drafter GitHub app

1. Install the <a href="https://probot.github.io/apps/release-drafter/" target="_blank">Release Drafter GitHub app</a> to this repository **only**.
1. Open a [new pull request] with `base: release-v1.0` and `compare: config-release-drafter`. This will add the configuration file for Release Drafter to this repository.

## Finalizing releases

It's important to be aware of the information what will be visible in that release. In the pre-release, the version and commit messages are visible.

![image](https://user-images.githubusercontent.com/13326548/47883578-bdba7780-ddea-11e8-84b8-563e12f02ca6.png)

### Semantic versioning

Semantic versioning is a formal convention for specifying compatibility. It uses a three-part version number: **major version**; **minor version**; and **patch**.  Version numbers  convey meaning about the underlying code and what has been modified. For example, versioning could be handled as follows:

| Code status  | Stage  | Rule  | Example version  |
|---|---|---|---|
| First release  | New product  | Start with 1.0.0  | 1.0.0  |
| Backward compatible fix  | Patch release  | Increment the third digit  | 1.0.1  |
| Backward compatible new feature  | Minor release  | Increment the middle digit and reset the last digit to zero  | 1.1.0  |
| Breaking updates | Major release | Increment the first digit and reset the middle and last digits to zero | 2.0.0 |

Check out this article on [Semantic versioning](https://semver.org/) to learn more.

## Finalize the release

Let's now change our recently automated release from _draft_ to _latest release_.

### :keyboard: Activity: Finalize release

1. Go to the [**Releases** page] for this repository.
     - You can click the link above, or click the **Code** tab at the top of your repository. Then, find the navigation bar below the repository description, and click **1 release**.
1. Click the **Edit** button next to your draft release.
1. Using semantic versioning, then type `v1.0.0` as your release title.
1. Include a description of the changes made in this branch.
1. Click **Publish release**.

## Hotfixes
"Hotfixes", or a quick fix to address a bug in software, are a normal part of development. Oftentimes you'll see application updates whose only description is "bug fixes".

When bugs come up after you release a version, you'll need to address them.

Create a branch(bug-fix), pull request, and suggested a fix. The suggested change will be merged into the master branch. Later we will `cherry-pick` the hotfix commits into the release branch.

## Approve the backport pull request

If you have previous release branches that are impacted by this bug, you might need to make a few retroactive pull requests. Generally, we do this by using [`git cherry-pick`](https://git-scm.com/docs/git-cherry-pick) to apply just those commits that should be backported.

In our case, no new changes have been merged into master since we shipped our hotfix, so we can merge the entire branch as is. 

### :keyboard: Activity: Backport the hotfix to release v1.0