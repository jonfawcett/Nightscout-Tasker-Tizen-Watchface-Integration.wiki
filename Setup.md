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

## 2. Setting Up Apps

We need to set a few things up for everything to run smoothly. Some of these instructions will vary based on your devices, but the general details are the same.

### Prevent the Phone from Killing Apps
Because we will be relying on Tasker and Watchmaker to always run for updates, we need to ensure the apps do not get terminated by the system or when killing other apps from app switcher.

For the system, head to your phone settings and search for `Optimize` or `Battery`. You are looking for settings that will usually be called Optimize Battery Usage or something similar. In this section, you need to turn off Battery Optimization for Tasker, Watchmaker, and Autotools.

To prevent accidentally killing the apps yourself, open App Switcher/Recent Apps and Lock all 3 of the same apps. This can be different based on phone, but usually it is 1) clicking the app icon and select Lock 2) Dragging the preview partially in one direction or 3) tapping a dedicated menu option near the preview

## 3. Setting Up Watch
On your watch, you will need to change your face to the Watchmaker face. Usually this is done by long-press on the watch face. While you shouldn't need any specific changes, you may also want to review the watchmaker settings in case there are other watch face functions you would like to change (such as C/F for temperature). To access this, triple tap the watch face and then tap the left arrow through each of the settings. When you are finished, tap the right arrow until you reach the watch face again.

## 4. Setting Up Tasker
Next you will need to setup the Task and Profile in Tasker.

### Task
Head over to the Tasker folder in the files of this GitHub repository. You will need to download and import 2 files for Tasker.
