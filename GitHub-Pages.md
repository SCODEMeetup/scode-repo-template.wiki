### Hosting your webpage

It isn't enough to simply create a webpage on GitHub. You must deploy your webpage to a web host that is connected to the internet. You could deploy a web page to a simple host, or as your web pages become more dynamic, you can use services like Heroku.

GitHub Pages allow you to serve a static site from a repository.

### :keyboard: Activity: Enable GitHub Pages

1. Click on the [**Settings**](https://github.com/MathematicsCLtd/github-slideshow/settings) tab in this repository
1. Scroll down to the "GitHub Pages" section
1. From the "Source" drop down, select **master branch**
1. Click **Save**

Web hosts (and GitHub Pages) look for a file titled `index.html` and serve that up. Since there's no `index.html` file in our repository, GitHub Pages displays the contents of the README by default. Let's change this by adding the `index.html` file to our repository.