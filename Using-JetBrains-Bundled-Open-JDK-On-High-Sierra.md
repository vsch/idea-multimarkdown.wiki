Some users have reported not being able to use JavaFX WebView preview on OS X High Sierra: 10.13.x.
In my attempts running it under Parallels Desktop, the IDE would crash as soon as JavaFX preview
was created.

One solution is to use the Oracle JRE to run the IDE. The disadvantage is that the Open JDK
bundled by JetBrains has superior font rendering and other issues fixed. For my development
testing I create a merged JDK based on the JetBrains bundled JRE with missing files and
directories filled in from the Oracle JDK.

This allows me to run my IDE under test with the Open JRE and font rendering that I am used to
seeing.

This may also allow use of JavaFX WebView preview on High Sierra. If you find a solution please
let me know what needs to be added to the steps so I can update it for other users.

### Open JDK from bundled JRE

To create a JDK based on the JetBrains bundled JRE with files filled in from Oracle JDK for OS
X:

1. Copy the `jdk` directory from the JetBrains IDE application from `/Applications/JetBrains IDE
   Application/Contents` directory, or if using JetBrains Toolbox:
   1. find the application version in the toolbox directory for applications:
      `/Users/your-user/Library/Application Support/JetBrains/Toolbox/apps`, each application's
      sub-directory has a channel and in the channel multiple application versions. Find the
      version you use and copy its `Contents/jdk`

      ![JetBrainsToolbox-apps](img/JetBrainsToolbox-apps.png)

2. Copy the Oracle JDK, use the version that best matches the OpenJDK version, at the time of
   this writing it is 1.8u152. You can try newer versions and use the one that works for you.

3. Use a directory diff utility to find and copy files which are missing in the bundled JDK from
   the Oracle JDK. I have been using
   [Beyond Compare](http://www.scootersoftware.com/features.php) for visual diffs since version
   1.0.

   Here is what differences looked like for IDE release 2018.1.2 EAP bundled JDK on the left,
   Oracle 1.8u162 on the right:

   [![OpenJDK-Diffs](img/OpenJDK-Diffs.png)](http://www.scootersoftware.com/features.php)

4. Rename the merged jdk to something that will convey its open jdk version, like
   `openjdk1.8.0_152_release_1136`
5. Copy the merged jdk to your `/Library/Java` directory

6. Open your JetBrains IDE and change its boot JDK to use the merged JDK, Hold down left SHIFT,
   hold down OPTIONS and COMMAND then press the `/`. You should see the maintenance dialog:

   ![BeyondCompare-diff_1](img/IDE-maintenance.png)

7. Select `Switch Boot JDK...` and hit ENTER

8. Select your merged JDK from the list and hit OK.

9. The IDE will restart automatically.
