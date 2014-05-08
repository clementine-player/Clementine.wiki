## Introduction

These instructions are intended for Clementine developers who want to release a new version to the public.  If you just want to build Clementine from source, look at the CompilingFromSource page.

## Release candidate

It's usually best to make a release candidate about 1 week before the final release.

- Update the Changelog file by looking at the git log from the time of the last release.  Make sure you don't include commits that were made in master during the last release cycle and cherry-picked into a release.

- Create a git branch for the release:

        git checkout -b release-1.1

    All development should still happen in the master branch, and any commits that need to go into the release should be cherry-picked from master into the release branch:

        git cherry-pick -x [revision]

- Bump the version number of the branch.  Edit the `cmake/Version.cmake` file and:
    - Change the `CLEMENTINE_VERSION_MAJOR` and `CLEMENTINE_VERSION_MINOR` variables to match the version number.
    - Uncomment `CLEMENTINE_VERSION_PRERELEASE`.
    - Set `INCLUDE_GIT_REVISION` to `OFF`.

    For example:

        # Version numbers.
        set(CLEMENTINE_VERSION_MAJOR 1)
        set(CLEMENTINE_VERSION_MINOR 1)
        set(CLEMENTINE_VERSION_PATCH 0)
        set(CLEMENTINE_VERSION_PRERELEASE rc1)
        
        # This should be set to OFF in a release branch
        #set(INCLUDE_GIT_REVISION ON)

    Commit this change.  The commit will be merged back into trunk after the release is complete.  Push the new branch to the repository with:

        git push -u origin release-1.1

- Build the binaries.  Go to the [builders page on buildbot](http://buildbot.clementine-player.org/builders) and scroll down to the `Force Selected Builds` section:

    - Select the Deb and Rpm builders that you want to target.  As a rule of thumb, we target the two most recent Fedora versions, all Ubuntu versions since the last LTS release, and Debian Squeeze.
    - Select the MinGW-w64 Release builder and the Mac Release builder.
    - Enter your username and password.
    - In `Branch to build` enter the branch name that you created earlier (`release-1.1`).
    - Click `Force build`.

    Monitor the build on [the grid page](http://buildbot.clementine-player.org/grid).  It will take 1-3 hours to build everything, depending on how many other builds were queued at the time.

- Build the source tarball.  We don't have a buildbot step for this yet so you have to do it in your local checkout:

        cd bin
        cmake ..
        cd ../dist
        ./maketarball.sh

    This will create a .tar.gz file in the current directory with a name like `clementine-1.1.0rc1.tar.gz`.

- Gather all the binary and source packages together into one directory on your local machine.  Buildbot will put the binary packages you told it to build into http://builds.clementine-player.org/

- If the set of packages you built was different to the last time we did a release, edit the constants at the top of the `dist/googlecode_upload_all.py` file.  For example, you might need to add another Fedora or Ubuntu version.  When it's up to date, run that script from the directory you copied all the packages into:

        python ~/src/clementine/dist/googlecode_upload_all.py 

- Send an email to the mailing list to announce the release candidate.  You should include a short summary of the major features and link readers to the full changelog and the downloads page.  For example: https://groups.google.com/forum/?fromgroups=#!topic/clementine-player/3jPLPYKVuAU

- Change the topic in the IRC channel to announce the release candidate and link to the downloads page.  For example:

        Clementine 1.1 Release Candidate out | http://code.google.com/p/clementine-player/downloads/list

## During the release candidate phase

- If any major bugs are found (or you have a new idea for nyanalyzer cat), make commits to master and then cherry-pick them across to the branch by:

        git cherry-pick -x [revision]

## Final release

- At the end of the release candidate phase you should update the Changelog file with any changes that were done in master and then cherry-picked into the release branch.  You should make this change to the Changelog in master and then cherry-pick it across, just like a normal bugfix.

- Bump the version number of the branch.  Edit the `cmake/Version.cmake` file and:
    - Comment out `CLEMENTINE_VERSION_PRERELEASE`.

    For example:

        # Version numbers.
        set(CLEMENTINE_VERSION_MAJOR 1)
        set(CLEMENTINE_VERSION_MINOR 1)
        set(CLEMENTINE_VERSION_PATCH 0)
        # set(CLEMENTINE_VERSION_PRERELEASE rc1)
        
        # This should be set to OFF in a release branch
        #set(INCLUDE_GIT_REVISION ON)

    Commit this change to the release branch (don't put it in master yet).

- Build the binaries and the source tarball exactly the same as you did for the RC.

- While everything is building you can take 4 screenshots that demonstrate some of the new features in the new release.  I try to make sure we have screenshots of each platform (Windows, OS X and Linux).  Once you've taken 4 screenshots:
    - Make sure you've checked out the `appengine` repository ([instructions](http://code.google.com/p/clementine-player/source/checkout?repo=appengine)) and installed the [appengine SDK for Python](https://developers.google.com/appengine/downloads).
    - Put the full-sized screenshots in the `clementine-player.appengine/www.clementine-player.org/static/screenshots` directory.  Follow the naming convention of all the other files in there.
    - Make thumbnails of each screenshot:

            cd ../thumbnails
            ./makethumbnail.sh ../screenshots/clementine-1.1-1.png
            ./makethumbnail.sh ../screenshots/clementine-1.1-2.png
            ./makethumbnail.sh ../screenshots/clementine-1.1-3.png
            ./makethumbnail.sh ../screenshots/clementine-1.1-4.png

    - These images are stored in the appengine repository so we have them somewhere in version control, but they aren't actually served from appengine because we'd soon hit the bandwidth quota.  You have to rsync them to images.clementine-player.org, which is hosted on Zaphod:

            rsync -rav thumbnails screenshots zaphod:/var/www/clementine-player.org/images/

        Verify that your images show up by looking in http://images.clementine-player.org/screenshots/

    - Either commit these screenshots to the appengine repository now or do the next step first and commit everything in one go.

- Update the `www.clementine-player.org/data.py` file in the appengine repository with information about the new release:
    - Update the `LATEST_VERSION` constant.
    - Add a new dictionary to the `SCREENSHOTS` array.
    - Add new entries to the `DOWNLOADS` array, one for each package we're building this time.
    - If we've added a new Ubuntu or Fedora type, add it to `DISPLAY_OS`, `SHORT_DISPLAY_OS` and `OS_LOGOS`.
    - Write a short paragraph describing the new stuff in the release and add it to the end of `NEWS`.  Be sure to take today's timestamp by running:

            python -c "import time; print int(time.time())"

    - Update the list of features at the top of `main.html` in the same directory with any cool new features in this release.
    - Run `make` in the `www.clementine-player.org` directory to update the language files.
    - Check the site looks ok by running the appengine dev-appserver:

            dev_appserver.py .

    And then going to http://localhost:8080/ in a web browser.

    - If everything looks good commit these changes to the appengine repository, but don't push to the live appengine site until everything else is done.

- Gather all the binaries together in a directory on your local machine and upload it to Google Code just as you did for the RC.

- Go to the downloads page on Google Code and mark all the old downloads as Deprecated.  This includes the last stable version as well as the release candidate you uploaded a week ago.

- Give the newly uploaded files the Featured label so they show up on the home page.

- [Update the Google Code project summary](http://code.google.com/p/clementine-player/admin):
    - Move the old news to the old news section and insert the news for this release.  If you copy and paste the news you wrote for the website remember to convert any links into wiki markup style.
    - Update the screenshot URLs.
    - Add any new features to the list at the top.

  There's no way to preview this summary before you save, and it's not version controlled, so be careful.

- Deploy the website to appengine:
    - Update the `version` field in the `app.yaml` file to match the number of this release.  Using a new app version number like this lets us test and maybe rollback this version of the website using Appengine.
    - Push this version of the website by running:

            appcfg.py update .

    Test that this looks good by going to the special versioned appspot URL http://release-1-1.clementine-web.appspot.com/ (change the 1-1 part).

    - Make this new version the default by going to the Versions tab on https://appengine.google.com/
    - Don't forget to commit the change to the `app.yaml` file.

- Tag the release branch in git.  Be sure to tag the exact revision that you released:

        git checkout release-1.1
        git tag -s 1.1
        git push --tags

    Sign the tag with a GPG key that's associated with you in Launchpad.

- Merge the release branch back into master.

        git checkout master
        git merge release-1.1

    Also make a new commit in master to change `cmake/Version.cmake` and enable `INCLUDE_GIT_REVISION` again.

- Upload packages to the stable PPA.

        cd dist
        ./uploadtoppa.sh tags/1.1 lucid
        ./uploadtoppa.sh tags/1.1 maverick
        ...

    You'll need to do this once for each of the PPAs.

- Sign the release for Sparkle

        sign_update.rb clementine-1.1.dmg sparkle_priv.pem

- Update the [sparkle feed](http://data.clementine-player.org/versions)

## TODO

- Emailing the list and updating the IRC topic
- Updating kde-apps.org and qt-apps.org
- Updating freshmeat
- Updating the Windows sparkle feed