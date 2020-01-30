The steps are fairly simple, but need to be followed precisely.

**_If you do not currently have a Nightscout site running and fully functioning, stop here and visit http://www.nightscout.info/wiki/welcome/set-up-nightscout-using-heroku before proceeding_**

## 1. Installing Apps

Now would be a good time to jump over to your phone and open this page. The links below can be clicked directly to install.

### Phone Apps from Google Play
[Tasker](https://play.google.com/store/apps/details?id=net.dinglisch.android.taskerm) - This is the brains that will run an automated task on your phone to query Nightscout every 2 minutes.

[AutoTools](https://play.google.com/store/apps/details?id=com.joaomgcd.autotools) - This is a Tasker plugin that allows the automation to parse through the Nightscout json data easily. After installing, you will need to open the app and start a free trial or purchase it via in-app purchases.

[Watchmaker](https://play.google.com/store/apps/details?id=slide.watchFrenzy) - This is the app to create the watchfaces. You will need to purchase the premium option either in-app or by installing the [add-on app from this link](https://play.google.com/store/apps/details?id=slide.watchFrenzy.premium) 

### Watchface App
This link is for Samsung Galaxy watches. If someone can provide instructions and a link for the Android Wear, I can add them here.

[Watchmaker Companion App](http://apps.samsung.com/gear/appDetail.as?appId=slide.watchFrenzyw)

## 2. Configuring Apps

We need to set a few things up for everything to run smoothly. Some of these instructions will vary based on your devices, but the general details are the same.

### Prevent the Phone from Killing Apps
Because we will be relying on Tasker and Watchmaker to always run for updates, we need to ensure the apps do not get terminated by the system or when killing other apps from app switcher.

For the system, head to your phone settings and search for `Optimize` or `Battery`. You are looking for settings that will usually be called Optimize Battery Usage or something similar. In this section, you need to turn off Battery Optimization for Tasker, Watchmaker, and Autotools.

To prevent accidentally killing the apps yourself, open App Switcher/Recent Apps and Lock all 3 of the same apps. This can be different based on phone, but usually it is 1) clicking the app icon and select Lock 2) Dragging the preview partially in one direction or 3) tapping a dedicated menu option near the preview

## 3. Configuring Watch
On your watch, you will need to change your face to the Watchmaker face. Usually this is done by long-press on the watch face. While you shouldn't need any specific changes, you may also want to review the watchmaker settings in case there are other watch face functions you would like to change (such as C/F for temperature). To access this, triple tap the watch face and then tap the left arrow through each of the settings. When you are finished, tap the right arrow until you reach the watch face again.

## 4. Configuring Tasker
Next you will need to setup the Task and Profile in Tasker. These steps can all be done on your phone.

### Task
You will need to download and import  1 file for Tasker. The files are in the Code section on this repository or you can use the links below. OpenAPS users...you may be able to do simple edits to the Loop version to make it work for you.

In Chrome on your Phone, Long Press and select Download Link

[Loop Users Task](https://raw.githubusercontent.com/jonfawcett/Nightscout-Tasker-Tizen-Watchface-Integration/master/Tasker/Nightscout_Watchmaker_Loop.prf.xml)
- Task includes all variables described and pulls the Looping variables from the devicestatus endpoint

[AndroidAPS and Manual Entry Users Task](https://raw.githubusercontent.com/jonfawcett/Nightscout-Tasker-Tizen-Watchface-Integration/master/Tasker/Nightscout_Watchmaker_extended.prf.xml)
- Task includes all variables described but pulls the extended variables from the pebble endpoint

[Simplified Task](https://raw.githubusercontent.com/jonfawcett/Nightscout-Tasker-Tizen-Watchface-Integration/master/Tasker/Nightscout_Watchmaker.prf.xml)
- Task only includes BG, Trend Direction, Delta, Graph

After downloading the XML file, open Tasker and select the Profiles tab at the top. Tapping the Profiles tab again while open, will open the menu to select Import Profile. Tap the Phone icon at the bottom right to browse to your download folder and select the downloaded XML file. Accept the warning and you should now have a Nightscout Watchmaker profile and task listed.

You need to make 1 change to the task to setup your Nightscout URL. In the Tasks tab, tap on the task and then select item #2 Variable Set. You will notice the To field says "Tap here and change..." Delete the instruction text in that field and change it to your unique Heroku name. This should be https://` [JUST THIS PORTION] `.herokuapp.com

After the variable is set, click the play button at the bottom. All items should receive a green dot next to them. If they don't, go back through and double check the steps above.

