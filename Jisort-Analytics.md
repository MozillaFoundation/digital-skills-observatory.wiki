# Jisort Analytics

## What kind of analytics does Jisort collect?

Jisort's analytics system tries to capture user activity as it pertains to the tutorials they view and the things they click on. It captures events like `Home screen started`, `Icon Quiz Finished`, `Tutorial slide`, `Tutorial opened`, and `Topic clicked` and records a time for each to paint a picture of the user's activity. For example, when a tutorial is chosen from the home screen, the analytics system records which one. Flipping through the screens of a tutorial will be captured subsequently.

A typical analytics log file look like this:
```
[Tue Aug 09 10:17:07 EDT 2016] Home screen started
[Tue Aug 09 10:17:07 EDT 2016] Resumed DSO Activity -> (DashboardActivity)
[Tue Aug 09 10:17:08 EDT 2016] Topic clicked -> (icons)
[Tue Aug 09 10:17:08 EDT 2016] Resumed DSO Activity -> (FindIconsActivity)
[Tue Aug 09 10:17:09 EDT 2016] Icon List icon clicked -> (settings)
[Tue Aug 09 10:17:10 EDT 2016] Icon List icon clicked -> (facebook)
[Tue Aug 09 10:17:11 EDT 2016] Icon List icon clicked -> (wifi)
[Tue Aug 09 10:17:11 EDT 2016] Icon List icon clicked -> (app)
[Tue Aug 09 10:17:11 EDT 2016] Icon List icon clicked -> (account)
[Tue Aug 09 10:17:16 EDT 2016] Icon Quiz Finished -> (5)
[Tue Aug 09 10:17:17 EDT 2016] Resumed DSO Activity -> (FindIconsActivity)
[Tue Aug 09 10:17:18 EDT 2016] Resumed DSO Activity -> (DashboardActivity)
[Tue Aug 09 10:17:19 EDT 2016] Topic clicked -> (data)
[Tue Aug 09 10:17:19 EDT 2016] Tutorial opened -> (data)
[Tue Aug 09 10:17:19 EDT 2016] Resumed DSO Activity -> (TutorialSlideActivity)
[Tue Aug 09 10:17:22 EDT 2016] Tutorial slide -> (data, 1)
[Tue Aug 09 10:17:22 EDT 2016] Tutorial slide -> (data, 2)
[Tue Aug 09 10:17:22 EDT 2016] Tutorial slide -> (data, 3)
```

## How does Jisort collect analytics?
A very simple class at [`/app/src/main/java/com/mozilla/hackathon/kiboko/Analytics.java`](https://github.com/mozilla/Mozilla-DSO-Quiz-Application/blob/master/app/src/main/java/com/mozilla/hackathon/kiboko/Analytics.java) exposes a very simple function for feeding analytics into analytics files. After importing the `Analytics` class, `public static void add(String name, String data)` can be called from anywhere in the codebase using `Analytics.add(...)`, where the `data` parameter is *optional*.

Some examples:
```
Analytics.add("Home screen started");
Analytics.add("Icon Quiz Finished", new Integer(score).toString());
Analytics.add("Tutorial slide", mTopic + ", " + new Integer(mPager.getCurrentItem()).toString());
Analytics.add("Tutorial opened", mTopic);
Analytics.add("Topic clicked", topic.getTag());
```

The `Analytics` class tries to write an analytics file called `.jisort_analytics.txt` each time the `add` function is called, but will queue entries if 5 seconds have no elapsed between calls. So, at maximum, analytics files are saved once every 5 seconds.

The main analytics file cannot exceed 100000 bytes (100 KB). When it reaches this size, `.jisort_analytics.txt` is copied to `.jisort_analytics.1.txt` and `.jisort_analytics.txt` is reset to be blank. So, at maximum, there are two analytics files, which occupy 200 KB of space:

```
.jisort_analytics.txt
.jisort_analytics.1.txt
```

For more details, see the code [on github](https://github.com/mozilla/Mozilla-DSO-Quiz-Application/blob/master/app/src/main/java/com/mozilla/hackathon/kiboko/Analytics.java).

## Where does Jisort store analytics?
Analytics files are stored in the default public `Download` folder (e.g. `/storage/emulated/legacy/Download`). Usually, there will be only 1 analytics log file, but in case of a lot of activity, there will be 2. 

## How can I retrieve analytics files?

### Via Easteregg (the coolest option)
* Open Jisort.
* Open the Icon Quiz (the first item on the home screen).
* Click on the Wi-Fi icon 10 times.
* Click and hold the Wi-Fi icon (i.e. the 11th click).
* When the share menu appears, choose the most appropriate option.

For instance, choosing GMail will launch the GMail app and attach one or both analytics files to a new email which you can send to yourself.

### Via USB or Bluetooth

If access to the `Download` folder is possible, you can use an app or native Bluetooth functionality to retrieve the analytics files. You may need to find an option within the Android system to make hidden files visible (since `.jisort_analytics.txt` is hidden by convention).

If the phone is connected via USB, it is possible to use `Android File Transfer` or similar to retrieve the analytics files. If [USB debugging](https://www.kingoapp.com/root-tutorials/how-to-enable-usb-debugging-mode-on-android.htm) is enabled, it is also possible to use `adb` to collect these files using `adb pull`.