Welcome to the original Z Flip 3 launcher. Now a complete home experience on the cover screen.

Disclaimer: This app does not and will not run in Flex mode, as this functionality is performed through the use of a blocking view over the main screen. While a black overlay does reduce the amount of battery consumed by keeping the screen running, battery consumption in this mode is equivalent to the cover screen with launcher and overlay running simultaneously with the main screen and any unfinished apps currently being displayed.

## Initial SamSprung Setup

If you would like to prevent incompatibility with Settings, Developer Options provides a toggle to allow overlays. This presents some risk for untrustworthy apps to interact with your device settings and should only be enabled if you trust all apps with overlay permission.

When launching the app, only the main switch is required. Once you've provided overlay permission, turning on the screen with the device closed launches the app. That's it. No widget selection.

The extended menu below the main toggle includes support and donation options. The first button displays the current build number and clicking it when it turns red will install updates. The second option will save or send a logcat, depending on whether you have access to automated reports. The last two options are for PayPal and Google Play donations, respectively.

Before reporting an issue, please make sure to install any pending updates. This can be done simply by launching the settings page. A popup will appear if there is a new update. The app (and cover overlay) will resume once it is installed.

PayPal and Google Play donations are accepted. Donations are completely optional, but are greatly appreciated and fund the creation of new features. Please keep in mind that many of these features are the driving motivation for other apps, too.

The final menu item is the current version identifier. This item does not perform any special actions.

### Permissions

Accessibility will allow the navigation buttons and keyboard to function, along with providing notifications on the app drawer. The accessibility service is strictly designed to display notifications. All other accessibility actions are one way and do not read any information from the device.

Enabling accessibility will reveal the "Keyboard (IME)" settings. This is used to enable the onscreen keyboard. It only needs to be enabled as an option. It is not recommended to set it as default.

Notifications will enable the Android notification listener service. This is a lightweight and recently reliable method to retrieve notification content and interact with it. This service cooperates with accessibility to provide better notifications.

Usage statistics will allow the drawer to sort the app list by most recently used apps. This is done based on the last hour. When enabling this option, you will see your most recently used apps move to the bottom of the list on the bottom of the page.

Write settings allows launching apps that would otherwise crash due to incompatible configurations. All workarounds used are meant to be temporary and are reset whenever they are no longer required.

### UI Options

The toggle button allows customizing the drawer as a list with text or a grid of icons. Click the button to swap between options.

The color bar is a theme option. Click the bar to reveal the sliders and customize your theme. There are no preset themes. The color you choose will be used throughout the various menus and icons of the cover interface.

If storage permission is provided, your wallpaper will also be used as a background in both the settings page and on the cover screen. This allows you to retain the personalization you've already done.

The list of apps are the ones that will be in your drawer. Toggle to hide. The app lists update with install and uninstall actions, so they will always remain current. Apps are shown by default, so return any time to hide them.

## SamSprung Navigation

Swipe up on the cover screen to reveal the app drawer. Much of the interface is obvious, but there are also some gestures.

Swipe right to left to open the widget panels. From the widget panel page, long press either button to exit the widget pages. More information about the widget panel is included in the section below.

Swipe left to right to reveal search, if accessibility in enabled. Once search results are shown, swipe in either direction to clear the search. Close the search by pressing the "DONE" button on the keyboard.

Swipe down to close the app drawer and return to the stock launcher view. This allows accessing the stock home screen and widgets. Swipe up at any time to return to the app drawer.

The app drawer includes a status bar, but it has been placed on thee bottom. Slide this bar up to reveal a collection of quick toggles and notifications.

The quick toggles, in order of appearance, are WiFi / Data, Bluetooth, NFC, sound, do not disturb (DnD), and flashlight. Clicking any one of the toggles will change its current state or provide the necessary options to do so.

Notifications can be long clicked to open the activity assigned to them or clicked for available actions. All actions will apply to the main status bar, too. Keep that in mind before dismissing anything important.

There are two forms of dismissing notifications. A cancelled notification is silenced, but still considered a pending notification and may reappear later. This is what happens when swiping a notification from the list. 

A notification is marked seen when it can be confirmed that the recipient was shown the notification. Clicking a notification will reveal a dismiss button, when available, that will also mark the notification as seen.

## App Navigation Bar

When launching an app, a navigation bar becomes available. Swipe up from the bottom to reveal the three buttons. 

The first (and the app icon) is the app drawer. Opening the app drawer will show your installed apps, but also includes a sliding drawer of its own. This drawer is where notifications are displayed and provides access to a collection of quick toggles. Toggle state is reflected on the drawer, along with the time and battery level for the device.

The second (the house) is the home button. This is used from any app or the drawer to return to the stock cover screen. This is an effective means to retain access to the collection of professional widgets provided with the phone, rather than attempt to replace them with imitations.

The third (the arrow) is the back button. This can be used to simulate pressing the system button when accessibility is enabled. Without accessibility, it will simply return the app in use to a fresh launch state.

Clicking the "SamSprung" text will shut the navigation bar.

Opening the phone while viewing an app will resume the app on screen. Exiting an app by returning to the drawer, home, or turning off the screen will place the app in the background. It can still be resumed through the recents button on the main screen.

## SamSprung Keyboard

Close the cover, go to an app, click a text box, and start typing. It works much like the stock Android keyboard, only smaller.

Use the direction keys at the bottom to swap between letters and the number pad. Additional pages will be added in future releases.

Press the X at the bottom to close.

## System Widget Panels

The widget panels are launched from the drawer. Swipe from right to left to display the widget pages. 

Add a widget by clicking the widget button in the top right. Click a preview and it will be added to the current page (or next page if the current one is occupied).

Click the trash can in the bottom right to delete the current widget. Views lock into place, so there is little risk of accidentally deleting a widget on any other page.

Long click the widget button to return to the app drawer or long click the delete button to return to the stock launcher with the app drawer closed. Turning off the screen will also exit the widget pages.

Scroll between widgets by swiping right or left. There are as many pages as you can add widgets, but memory will eventually run out. All widgets are saved between uses.

## Closing Remarks

This app has only one paid feature. Donators can submit issues directly from the menu with a logcat already attached. This would have been a great way to provide better support for everyone, but it was abused. The reality is that paying users take such things a little more seriously than someone passing though.

There are a number of other features that are not visible when using SamSprung, but play a large role in making it run. These features, some proprietary, have all been written over the last year. 

The project was originally released as a completely open source download, but has since become privately sourced. While it remains free, the source has been withheld due to suspected abuse of the licensing. There is no shame in selling something that improves upon it. After all, many paid apps started with a tutorial. Credit where credit is due. 