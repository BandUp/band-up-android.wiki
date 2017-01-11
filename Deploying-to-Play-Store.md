When you are ready to deploy a beta version to the Play Store, follow these steps.

1. If you are deploying a build with a new version name, change the ```versionName``` in the ```AndroidManifest.xml``` file according to these rules:
    - ```1.0.x``` This is primarily a bug fix version.
    - ```1.x``` This version has bug fixes and a few new features.
    - ```x.0``` This version has major new features.
2. Commit all changes to ```master```. Then merge all changes from ```master``` into ```deploy-beta```.
    - GitKraken
        - The ```master``` branch needs to be ahead of ```deploy-beta```
        - Simply drag the local ```master``` branch onto the ```deploy-beta``` branch and select ```Merge master into deploy-beta```
       
    - Git commands
        - ```git checkout deploy-beta```
        - ```git merge master```
3. Push the changes of ```deploy-beta``` to GitHub.
4. **IMPORTANT:** Make sure you are not on the ```deploy-beta``` branch!
5. Continue your work on ```master```.

A push to ```deploy-beta``` triggers a workflow on bitrise.io that runs all code, tests and then deploys to the beta section of the Play Store.

You can publish any number of updates with the same ```Version Name``` to the beta section of the Play Store. But after you promote to production, you need to change the ```Version Name```, according to the rules described above, when releasing a new beta version.

For more explanation on version names see the *"Major versus Minor App Updates"* section in this article: [How Often Should You Update Your App?](https://savvyapps.com/blog/how-often-should-you-update-your-app)


When Bitrise has compiled the code, open up the build that ran the ```deploy``` workflow and find the ```Apps & Artifacts``` section.
There you'll find a file called ```mapping.txt```.
Download that file and upload it onto the Google Play Developer Console. To do that:

1. Open the Band Up app on the Google Play Developer Console.
2. Click on ```Crashes & ANRs``` and then ```Deobfuscation Files```.
3. Upload the file to the version that corresponds to the build number of the Bitrise build number.