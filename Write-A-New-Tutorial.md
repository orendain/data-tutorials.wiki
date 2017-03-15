## Introduction

The community has provided a format to follow, and corresponding templates to use, when writing tutorials.  This ensures that the tutorial is clear, orderly, and that readers are able to follow along smoothly.

## Prerequisites

-   Have experience with Markdown. If you are new to Markdown, visit [Appendix A: New To Markdown?](#appendix-a-new-to-markdown)
-   Be familiar with [Contributing Tutorial Updates](https://github.com/hortonworks/big-data-tutorials/wiki/Contribute-Tutorial-Updates)

## Outline

-   [Create A New Issue](#create-a-new-issue)
-   [Creating A Single Tutorial](#creating-a-single-tutorial)
-   [Creating A Tutorial Series](#creating-a-tutorial-series)
-   [Naming And Placing Your Tutorial](#naming-and-placing-your-tutorial)
-   [Review And Make A Pull Request](#review-and-making-a-pull-request)
-   [Appendix A: New To Markdown?](#appendix-a-new-to-markdown)

## Create A New Issue

So that the community can provide some feedback, it's a good idea to [create a new issue](https://github.com/hortonworks/big-data-tutorials/issues/new) and outline the tutorial you will be working on and what will be covered.

## Creating A Single Tutorial

As a jumping off point, the community has put together a [tutorial template](https://github.com/hortonworks/big-data-tutorials/tree/master/tutorials/templates/tutorial-template).  You can also find it in your forked repository under the directory path `/tutorials/templates/tutorial-template`.

The template includes stubs and explanations of required sections as well as snippets of common Markdown you can use.  Feel free to copy this template and use it as a starting point for your new tutorial.

Your tutorial folder will look like this:
```
|-- name-of-your-tutorial-or-tutorial-series/
    |-- tutorial.md
    |-- assets/
        |-- your-images-here.jpg
        |-- your-files-here.txt
```

> Note: Keep your tutorial file named `tutorial.md`.

## Creating A Tutorial Series

If you find that your tutorial is taking a long time to go through as a reader, or if there are multiple concepts that would be better explained in seperate files, consider instead creating a tutorial _series_.  A tutorial _series_ is simply a collection of regular tutorials, though with a common use case or objective.  The first tutorial of a series should be an introduction.

There is a [tutorial series template](https://github.com/hortonworks/big-data-tutorials/tree/master/tutorials/templates/tutorial-series-template) available.  You can also find it under the directory path `/tutorials/templates/tutorial-series-template`

Your tutorial series folder will look like this:
```
|-- name-of-your-tutorial-or-tutorial-series/
    |-- tutorial-0.md
    |-- tutorial-1.md
    |-- tutorial-2.md
    |-- assets/
        |-- your-images-here.jpg
        |-- your-files-here.txt
```

> Note: Your introductory page should be named `tutorial-0.md`, with the rest of the tutorials numbered in order `tutorial-1.md`, `tutorial-2.md`, etc.

## Naming And Placing Your Tutorial

Now that you have a tutorial or tutorial series created, let's correctly name your folder and place it in the right location in the repository.

Your tutorial folder should be all lowercase, with spaces replaced with dashes and no special characters included.

> Example: A tutorial titled "How To Get Started With Apache Storm" would have its folder named "how-to-get-started-with-apache-storm"

> Example:  A tutorial titled "Woah, NiFi Processors? A How-To Guide" would have its folder named "woah-nifi-processors-a-how-to-guide"

After you name your folder, you'll want t place it in the right location in the repository.  Place it in the folder of the platform for which it was written.  For example, if it was written for HDP 2.5, place it in `/tutorials/hdp/hdp-2.5`.  If it uses multiple components (e.g. HDP and HDF), place it under `/tutorials/cross-platform`.

## Review And Make A Pull Request

Before making a pull request and getting your tutorial merged into the repository, make sure that you satisfy this **contributor checklist**:

- [ ] Issue created, outlining the tutorial that you're creating
- [ ] All tutorial assets (images, files, etc.) stored in the tutorials' `assets` folder
- [ ] Checked for typos, broken links, missing images in the tutorial
- [ ] You've successfully tested the tutorial
- [ ] **Github issue referenced** in your pull request

## Appendix A: New To Markdown?

For reference material and getting up to speed with Markdown, visit [Mastering Markdown](https://guides.github.com/features/mastering-markdown/).
