## What is CI? Why should you care?

[CI](https://en.wikipedia.org/wiki/Continuous_integration) can help you stick to your team’s quality standards by running tests and reporting the results on GitHub. CI tools run builds and tests, triggered by commits. The results post back to GitHub in the pull request. This reduces context switching for developers, and improves consistency for testing. The goal is fewer bugs in production and faster feedback while developing.

There are several CI providers that integrate with GitHub. You can find some examples in the [GitHub Marketplace](https://github.com/marketplace/category/continuous-integration). With so many options, you can pick the best tool for the job.

The following diagram shows the relative percentage of the top 10 CI tools used with GitHub.com.

![image](https://user-images.githubusercontent.com/6351798/49671027-caeb0780-fa23-11e8-836e-dd4f1472a968.png)

Our analysis also shows that many repositories use more than one CI service. This allows individuals within teams to use their favorites, instead of feeling stuck on one option.

The tools that will work best for your project depend on many factors, including:

- Programming language and application architecture
- Operating system and browsers you plan to support
- Your team’s experience and skills
- Scaling capabilities and plans for growth
- Geographic distribution of dependent systems and the people who use them
- Packaging and delivery goals

All projects have different needs, ranging from standard unit tests to custom configuration. Version control is an important part of secure collaboration for code. Configuration as code adds the benefits of Git version control for test and build environments.

## What is Continuous Deployment?

**Continuous Deployment**, or **CD**, is an extended step that builds from the automation in CI. CD is automation at various stages, deploying new changes to the different environment.

The goal of CD is to reduce the time it takes to finish a project. Automation provides shorter feedback loops. This could look like faster testing cycles, or faster deployment and user feedback.

There are several ways to deploy your code changes. For this repository, we'll deploy with GitHub Pages. If you'd like to learn more about GitHub Pages, there are a [few learning lab courses](https://lab.github.com/courses?tag=GitHub%20Pages) you might be interested in.

When deploying with GitHub Pages, you can choose to deploy from several locations. 