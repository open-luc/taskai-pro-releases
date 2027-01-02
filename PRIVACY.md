# TaskAI Pro privacy policy

This is the privacy policy of TaskAI Pro, an app for Android and the Mac, made by open-luc. Last changed: January 2, 2027.

**In short:** what you write stays on your device, unless you make an account to have it on your phone and your Mac. You don't need an account. There are no ads, and nothing tracks you.

## What the app uses, and why

| What | Why | Where it goes |
| --- | --- | --- |
| Your tasks, habits, lists, notes and saved places | To show them to you and remind you | They are kept on your phone. If Android's own backup is on in your phone's settings, they are part of that backup, in your own Google account. The app also keeps a copy of each of the last 14 days, so you can go back to one. Those copies stay on the device |
| Your location, also when the app is closed or not in use. Only in the version from GitHub: the one from Google Play has no place reminders and never asks for your location | Only if you make a reminder for a place: to tell you when you arrive or leave | It stays on your phone. The app only remembers whether you are at the place |
| An address you type for a place | To find it. The rough area of a place you saved before, about 150 km wide, goes along, so that addresses nearby come first | Your phone's own address search, which is Google's on most phones |
| The events and calendars on your phone, only if you allow it | To show them next to your tasks, and to add, change or delete an event when you do that in the app | They stay in your phone's own calendar, and your calendar account, such as Google, keeps them in step the way it always does. If you also use the app on a Mac with your account, the events go to that account too, so the Mac can show them. You can turn that off in Settings, Calendar, and then they are taken off the server |
| Photos you add to a task or a list. The app asks each time, and only sees the ones you pick or take | To show them there | Smaller copies stay on your device, without the place they were taken. If you have an account, they go there too, so your other devices can show them. A photo you take off is deleted for good after 15 days |
| A link in a task or a list | To show the title and the picture of that page under it | The app opens the page once by itself, over an encrypted connection and without cookies, so that website sees your internet address, as on any visit. What it says stays on your device. You can turn this off in Settings, Lists, under Link previews |
| A sound you pick for your alerts | To play it | A copy stays on your device |
| Notifications, alarms and full screen alarms | To show your reminders on time | They stay on your phone. Alerts that Claude sends are the exception, see Instant alerts below |

## Only if you turn it on

| What | What it does | Where it goes |
| --- | --- | --- |
| Account | Keeps your tasks, habits, lists, notes, folders, saved places and settings the same on every device you sign in on | Your email address, your password, those things, your photos, the names of the devices you signed in on and the day you last used each go over an encrypted connection to Firebase, a service of Google, which keeps them for the app. Google keeps the password scrambled. Other users can't reach your things. The maker of the app runs the Firebase project and could technically open what is stored there, but only does so if you ask for help or the law requires it |
| Instant alerts, on a phone that is signed in to an account | Wakes your phone the moment something changed on another device, or Claude sends you an alert | Firebase Cloud Messaging, the message service of Google. It knows your phone by a number that is made for this app only (a Firebase installation ID) and an address that belongs to it. The address is kept in your account, and stops working when you sign out. A message about a change holds nothing of what you wrote. An alert from Claude holds its own text, and goes over encrypted connections. A phone without Google's services doesn't use this |
| Backup | Writes a copy of your tasks, habits, lists, notes and saved places to a file that you pick | The place you pick, for example your own Google Drive |
| Google Tasks | Keeps your tasks the same in both | Your own Google account, through a script that belongs to you |
| Claude | Lets the AI assistant Claude add and change things, in one of two ways. Directly, with the TaskAI Pro connector that you add to Claude: the app makes a second account that is only for Claude, and the connector keeps the key to it inside your own Claude, sealed. You sign in on the connector's page, and your password goes from your browser straight to Firebase. The connector runs at Cloudflare and stores nothing itself. That account may read and change your tasks, habits, lists, notes, folders, saved places and settings where they are stored, and see the list of your devices, so an alert can reach them. It can't reach your photos, your calendar events, your email address or your password, and it can't sign in to your own account. When one of your devices still has an older version of the app, what Claude asks for and a copy of your tasks and lists are kept with Claude's account instead. Or through your own Google Calendar: the app reads and deletes only the messages meant for it, and keeps a copy of your tasks and lists there for Claude to read. Claude's messages never change your other events | Directly: Firebase, like your account. Switching it off in Settings, Connected apps, Claude deletes Claude's account and everything in it. The other way: your own Google Calendar. What Claude does with it falls under [Anthropic's privacy policy](https://www.anthropic.com/legal/privacy) |
| Gemini | Lets Google's assistant Gemini add tasks, reminders and list items. You give Gemini a text that the app has ready, and from then on it puts an event in your own Google Calendar, with a title that starts with "TaskAI". The app turns that event into a task or a list item and deletes it from the calendar. It doesn't touch your other events, and Gemini can't read what is in the app | Your own Google Calendar. What Gemini does with what you say to it falls under Google's privacy policy. You can switch it off in Settings, Connected apps, Gemini |

What is in your Google account falls under [Google's privacy policy](https://policies.google.com/privacy).

## Updates and reports

The version from GitHub asks GitHub every few minutes whether there is a newer one, so it can tell you right away. You can turn that off in the settings, under Updates. GitHub then sees your internet address, as any website does. The version from Google Play leaves updates to Google Play.

If you report a bug or ask for a feature, the report holds what you wrote, the version of the app and of Android or macOS, the kind of device, your email address if you filled it in to get an answer, and the screenshots you added, if any. Adding screenshots needs an account, so nobody can fill the database with pictures. It goes over an encrypted connection to the app's database at Firebase, where only the maker of the app can read it. The maker deletes it once it is dealt with. You can also send it on GitHub instead, and everyone can read it there. None of your tasks or lists are in it.

## Nothing is sold or passed on

Nothing is sold, used for ads or given to anyone else. Without an account, the maker of the app gets none of this information, except a report you choose to send. With an account, it is stored with Google as described above, only to keep your devices the same.

## Removing your information

What you delete in the app goes to its trash and is gone for good after 30 days, or the time you pick in Settings, or right away if you empty the trash. Removing the app removes everything it kept on your phone. If you have an account, Settings, Account, Delete my account removes the account and everything stored with it. Without the app you can do the same on [the page to delete your account](https://taskai.shiftfilms.org/delete-account). Your devices keep their own copy. Copies in your own Google Drive, Google Tasks or Google Calendar are yours to delete there. That goes for events you added in the app too.

## Children

The app is not meant for children under 13.

## Questions and changes

Write to [support.taskaipro@gmail.com](mailto:support.taskaipro@gmail.com), or ask on [the app's page on GitHub](https://github.com/open-luc/taskai-pro-releases/issues). If this policy changes, the new one is put in the same place with its date.
