## Introduction

In this wiki, we cover how to use markdown and this repository to write a new article that you can easily post onto Hortonworks Community Connection (HCC).  By following the templates and instructions we provide, you'll be leveraging best practices for article writing and also write in a format that can be used to post on different blogs, including Hortonworks' tutorial site itself!

### Why Use Markdown and this Repository?

Typically, writing an article for community sites like Hortonworks Community Connection impose a couple of restrictions.  Among them is that your referenced images should already be hosted on a server somewhere, that you have an decent understanding of HTML.

Instead, we'll show you how to develop an article locally and have our scripts auto-build a copy/paste version of your article that you can drop into HCC.

## Prerequisites

-   Have experience with Markdown. If you are new to Markdown, visit [Mastering Markdown](https://guides.github.com/features/mastering-markdown/).
-   Have [Jekyll installed](https://jekyllrb.com/docs/installation).

## Outline

-   [Fork The Repository](#fork-the-repository)
-   [Creating An Article](#creating-an-article)
-   [Naming Your Article](#naming-your-article)
-   [Push to GitHub](#push-to-github)
-   [Run the Build Script](#run-the-build-script)
-   [Paste the HTML on HCC](#paste-the-html-on-hcc)
-   [Summary](#summary)

## Fork The Repository

**Fork** the repository so that you have your own version living on GitHub.  All of the assets (images, files, etc.) you use in your article will be pushed to your repository and automatically linked to from your article.

Clone _your repository_ locally.  All work below will be done on your local copy.

## Creating An Article

As a jumping off point, the community has put together an [article template](https://github.com/hortonworks/data-tutorials/tree/master/articles/article-template).  You can also find it in your forked repository under the directory path `/articles/article-template`.

The template includes stubs and explanations of required sections as well as snippets of common markdown you can use.  Feel free to copy this template and use it as a starting point for your new article.

Keep your bundled article folder in the `/articles` directory, alongside the template.

The structure should look like this:
```
|-- articles/
    |-- name-of-your-article/
        |-- tutorial.md
        |-- assets/
            |-- your-images-here.jpg
            |-- your-files-here.txt
```

> Note: Make changes to this template and develop your article. Be sure to keep the article file named `tutorial.md`.

## Naming Your Article

Now that you have an article, let's correctly name your folder.  Your article folder should be all lowercase, with spaces replaced with dashes and no special characters included.

> Example: An article titled "How To Get Started With Apache Storm" would have its folder named "how-to-get-started-with-apache-storm"

## Push to GitHub

Excellent, you have an article written and stored locally.  Push your changes to your repo on GitHub so that the images get uploaded.

## Run the Build Script

Now that you have your article ready to go, run the script located at `/builder/build_articles.sh`.

This script handles building your article from your markdown and automatically links to your images in your repository.  That way, you can copy/paste your article without having to worry about uploading images.

Your article's has now been generated.  Open that file with your preferred text editor to see the HTML.  You can find your article at:

```/builder/output/articles/name-of-your-article/tutorial.html```

## Paste the HTML on HCC

Copy the generated HTML and drop it into Hortonworks Community Connection by visiting <https://community.hortonworks.com/articles/create.html>

Fill in the required fields.  When you're ready to paste in your article's HTML, be sure to enter **HTML mode** by clicking the button shown below.

![HCC Post Page](assets/hcc-post-page.jpg)

## Summary

Success!  You have just posted an HCC article using markdown.  Let us know about your new article (preferably by making a pull request) - you might just see it featured on Hortonworks' tutorial site!
