## Application vs GitHub Application
There are many types of applications, like the apps you might have on your phone. In this course, we'll focus on **GitHub Applications**, apps designed to work on GitHub.

GitHub Apps allow you to change GitHub's surface-level functionality through webhooks and GitHub's APIs. GitHub Apps act as top-layer tools that you can use to customize and automate routine processes.

Please note that GitHub Apps are very different from OAuth Apps. These have a different installation flow and have different rules around how they handle their data and access. If you'd like to learn more, check out the documentation on [the differences between GitHub and OAuth Apps](https://developer.github.com/apps/differences-between-apps/).

## Get familiar with GitHub Apps

To learn more about GitHub Apps, you will install two on this repository. Make sure to install the apps on **this** repository only. Don't apply them to everything you have access to.

### :keyboard: Activity: Install your first apps :tada:

1. Install the <a href="https://probot.github.io/apps/wip/" target="_blank">WIP app</a> to this repository
1. Install the <a href="https://probot.github.io/apps/request-info/" target="_blank">Request Info app</a> to this repository

## Triggering GitHub Apps

Actions that a person or tool takes on GitHub can be used to trigger events. Creating an issue, making a commit, or leaving a comment, to name a few, are logged on GitHub. If GitHub doesn't use it, it can still be useful to other applications.

When you install an app, you give the app permission to receive some of this data from GitHub. That data allows the apps to react in ways that are useful to you. You can also allow the app to send information back, or change information completely.

It's important to mention that GitHub Apps are not people. You can't interact with them by doing things like using an @mention, or assigning them to review your work. On the other hand, they can do things that humans can't - like crunch big data, piece together networks of information and find bugs or errors that people wouldn't.

## App components

An app is like a home security system. It's equipped to watch your house at all times, but only notifies you for specific criteria.

Just like a home security system, a GitHub App only watches for specific actions, and then responds in predetermined ways.

## Trigger the WIP app

**WIP** is a common abbreviation to mean **work in progress**.

The app you've just installed is concerned with one action: changing the title of a pull request. Let's test it out and see what the result is by updating the title of this pull request.

### :keyboard: Activity: Test the app by editing the pull request title

1. To the right of the pull request title, click the **Edit** button
1. Add `WIP` to the beginning of the title
1. Click **Save**

## Request Info app
When a user opens an empty issue or pull request, the Request Info app will do exactly that -- request some more information.

## APIs and Webhooks
APIs and Webhooks go hand in hand, but the distinction between them is important.

- Webhooks are specific "noise" interpreters. They listen for specific events to occur as their trigger.
- When an event is triggered, the vastly more detailed GitHub API gives the bot an excessive amount of information (as a payload). The bot takes this payload, alters it slightly, and hands it back to GitHub's API, which delivers the change back to your repository.
- The GitHub API can send information that makes changes to the platform, but only when prompted via webhook.
- The GitHub API _and_ GitHub's webhooks are both key components of GitHub Apps.

Webhooks allow you to build or set up GitHub Apps which subscribe to certain events on GitHub. When one of those events is triggered, an HTTP POST payload response is sent to the webhook's configured URL.

### Probot & GitHub Apps

[Probot](https://probot.github.io/) is the basis of some of the coolest GitHub Apps out there. Most Probot Apps are already hosted, easy to install, and easy to discover. Probot is a framework to help you build GitHub Apps while using Node.js.

Want to learn more about Probot and GitHub Apps? Below are a few resources that will help you along your journey:
- [Probot Apps](https://probot.github.io/apps/)
- [Probot documentation](https://probot.github.io/docs/)
- [GitHub API documentation](https://developer.github.com/webhooks)
- [GitHub Marketplace](https://github.com/marketplace)

Here are some great examples of other Probot Apps:
- **[Stale](https://probot.github.io/apps/stale/)**: Closes issues and pull requests that have been around for a bit too long without activity
- **[Delete merged branch](https://probot.github.io/apps/delete-merged-branch/)**: After a merge, deletes the branch
- **[First timers](https://probot.github.io/apps/first-timers/)**: Creates an issue to help onboard new open source contributors to your community