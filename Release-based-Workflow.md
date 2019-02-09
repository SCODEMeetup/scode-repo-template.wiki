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