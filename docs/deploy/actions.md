---
title: GitHub Actions
parent: Deploy
nav_order: 2
---

# Deploy on GitHub Pages via GitHub Actions

GitHub Pages' default build process runs an older version of Jekyll and does not support plugins.
Since CB-CSV uses custom CollectionBuilder plugins to generate item pages and process data, they can not be built using the default GitHub Pages process. 

However, you *can* still host your site on GitHub Pages by using the [GitHub Actions](https://docs.github.com/en/actions) feature.
You can use a pre-made template file to set up Actions to build your site, so this is a great option available directly from the GitHub Pages settings.

## Prep Project Repository

1. Ensure your repository is public. Your repository must be public to use GitHub Pages unless you have a paid account (most users make their projects public anyway!).
2. Edit your "_config.yml" to ensure the `url` and `baseurl` values are set correctly for hosting on GitHub Pages following the pattern `url: https://username.github.io` and `baseurl: /repository-name`. Note, the default action will NOT build your site to a different location, the url and baseurl must match your actual repository details!

## Activate GitHub Pages

1. On your project repository's home page, click the "Settings" button (appears on the right along the tabs above the code area).
2. On "Settings" page, click "Pages" in the left side menu.
3. On the "Pages" page, under "Source", click the dropdown and select "GitHub Actions".
4. Below the "Source" dropdown, a box will appear under "Use a suggested workflow" titled "Jekyll". Click the "Configure" button.
5. This will open an editor page creating a new file named ".github/workflows/jekyll.yml" populated with GitHub's [starter Jekyll workflow](https://github.com/actions/starter-workflows/blob/main/pages/jekyll.yml). *Unfortunately as of 2026, the default "jekyll.yml" starter workflow is out of date and gives build errors!* Chose one of these options to update the action:
    - *Minimal:* update the version of Ruby listed in the default action file. Scroll down to around line 40 where it says `ruby-version: '3.1'`. Update the value to `ruby-version: '3.4'`.
    - *Complete:* replace the contents of the file with the updated CB version. Select all (Ctrl/Command + A) and delete content in the file editor. Copy the contents of the [cb-build.yml](https://raw.githubusercontent.com/CollectionBuilder/cb-csv-build-action/refs/heads/main/cb-build.yml) file and paste into the editor.
6. Click the green "Start commit" button, fill in the commit message as usual, and click the green "Commit new file" button.

Committing the action file to your repository will start the build process.
It may take a few minutes for the action to complete building and deploying your site.
You can monitor the progress by looking at the status icon displayed next to your most recent commit message or by checking the "Actions" tab of your repository.
Once the action successfully completes a green checkmark will appear and your site will be live. 

To find the URL you can visit "Settings" > "Pages".
For convenience, you might want to display the site URL on your home page:

1. Go to repository's home page.
2. On right side of the code area, look for "About" section and click on the cog icon to edit. 
3. In the "About" box, below the "Website" box, check the option "Use your GitHub Pages website", then click "Save". This will make it easy to access the site in the future!

Going forward, each time you push or directly commit to the repository, the action will rebuild the site. 
A green checkmark will appear next to the most recent commit that triggered a successful build.
If a red "X" appears next to your commit, the build failed and your updates will not be deployed--the last working version of the site will still be live.

### Build Errors

If you are getting build failures, first check your project's "Gemfile" and see if it is up to date with the current [CollectionBuilder-CSV Gemfile](https://github.com/CollectionBuilder/collectionbuilder-csv/blob/main/Gemfile).
Second, try replacing the contents of your GitHub Action workflow file with the content of this working version ["cb-build.yml"](https://github.com/CollectionBuilder/cb-csv-build-action/blob/main/cb-build.yml).
{:.alert .alert-red}

*As of May 2026, the default "jekyll.yml" starter workflow usually fails and gives errors!*
To fix, it is necessary to update the version of Ruby listed in the "jekyll.yml" action file. 
In the editor window, scroll down to the around line 40 where it says `ruby-version: '3.1'`. Update the value to `ruby-version: '3.4'`.

*As of January 2025, the default "jekyll.yml" starter workflow is broken in projects set up before 2025-01-14!* 
Due to [changes in the ubuntu-latest image](https://github.com/actions/runner-images/issues/10636), the GitHub Action will end up with errors in existing repositories. 
To fix it, edit the file ".github/workflows/jekyll.yml" in your repository. 
On line 37, replace `uses: ruby/setup-ruby@8575951200e472d5f2d95c625da0c7bec8217c42 # v1.161.0` with `uses: ruby/setup-ruby@v1`.
This should fix the error!
Alternatively, replace the whole file with a fresh copy of the update CB version ["cb-build.yml"](https://github.com/CollectionBuilder/cb-csv-build-action/blob/main/cb-build.yml).
New projects set up after 2025-01-14 are not impacted.

**Code formatting issues can cause confusing build errors:**
Some errors in your project can cause the Jekyll build fail, for example an extra space before keys in "_config.yml" or unclosed Liquid tags.
Visit the "Actions" tab of your repository to see detailed information about the error message to help debug the issue.
Next look at your Commit history, successful builds will have a green check mark, failures will have a red "x".
Look at the commit when the build error started--something was introduced by that change that broke it, so that is where to start debugging!

**Notes about Gemfile:**
Make sure your project has a "Gemfile". CollectionBuilder templates have one by default so this generally should not be an issue!
When developing a project on your local computer, bundler will read the Gemfile and generate a "Gemfile.lock" file recording the exact versions of all Gems used. 
By default CB has this file listed in the ".gitignore", thus it is not committed to your repository and is only kept on your local machine.
The lock file is specific to your OS, so unless you ensure the requirements for the container type used in the Action are added (i.e. usually Ubuntu 24.04) it will likely result in Action errors if committed to your repository.

**Some accounts may have GitHub Actions disabled by default:**
If you do not see the "Actions" tab in your repository's navigation (in between "Discussions" and "Projects"), it will need to be turned on first.
Visit the repository's "Settings", click on "Actions" in the left side nav menu, select "Allow all actions", and click "Save".

-------------

## Turn Off GitHub Actions

Sometimes you may want to take down a live site, for example if you were just using it for a demo or prototype and want to deploy a new version somewhere else.
GitHub Pages is just as easy to turn off as it is to activate:

1. In your repository, delete the Action file ".github/workflows/jekyll.yml".
2. On your repository, click the "Settings" button (appears on the right along the tabs above the code area).
3. On "Settings" page, click "Pages" in the left side menu.
4. On the "Pages" page, under "Source", click the dropdown and select "Deploy from a branch".
5. Then, under "Branch" section, change the dropdown button to "none", then click the "Save" button. 

After deactivating GitHub Pages, visiting the old URL will result in an 404 page.
Keep in mind that the repository still contains all the code--so you can always turn it back on!
