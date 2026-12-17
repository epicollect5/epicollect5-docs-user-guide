# Known Issues

### Error Code 1 (Mobile apps)

We've received several reports of users encountering an error labelled **"Code 1"** while attempting to save an entry with a photo on our mobile apps. This issue is predominantly observed on new installations and often resolves itself after reinstalling the app.

**Current Status:**

* We are actively monitoring these occurrences and testing various potential workarounds.
* Unfortunately, due to the sporadic nature of the issue and our inability to consistently reproduce it on our test devices, pinpointing the exact cause has been challenging.

**Temporary Solution:**

* If you encounter this error, we recommend uninstalling and then reinstalling the application. This has been effective for many users and may resolve the problem on your device.

**Next Steps:**

* Our development team is committed to resolving this issue and will continue to investigate and implement long-term solutions. We appreciate your patience and understanding as we work towards a fix.

<figure><img src="../.gitbook/assets/Error Code 1.jpg" alt="" width="375"><figcaption></figcaption></figure>

\
Community discussion, feel free to contribute ->\
[https://community.epicollect.net/t/mobile-app-error-code-1/886](https://community.epicollect.net/t/mobile-app-error-code-1/886)



## Lockdown Mode on iPhone

You may see this message when adding a project:

> Regex engine not available on this device. Whitelist Epicollect5 in Lockdown Mode and try again.

The same message may say _updated_ or _opened_ instead of _added_.

### What is happening

Your iPhone has a high-security setting called **Lockdown Mode**. While it is on, your iPhone switches off a part of the browser that Epicollect5 needs to check the rules (regular expressions) used by some projects.

This is a protection setting on your phone. There is nothing wrong with the project, and nothing wrong with Epicollect5.

### What it means

* The project cannot be added or updated on this phone while Lockdown Mode is on.
* If the project is already on your phone, some answer checks are skipped when you save entries.

### How to fix it

**Option 1 - allow Epicollect5 in Lockdown Mode**

1. Open the **Settings** app.
2. Go to **Privacy & Security** → **Lockdown Mode**.
3. Tap **Customise Websites** → **Apps** and turn off **Epicollect5**.
4. Reopen Epicollect5 and try again.

**Option 2 - use another device**

Add the project from a phone or computer that does not have Lockdown Mode on.

You can also turn Lockdown Mode off entirely if you don't need it. It is an extra protection meant for people who may be targeted by sophisticated attacks.

**Option 3 - do not use regex**

Remove regex patterns from the project&#x20;

### Your data is safe

Your entries and downloads are not affected.

### Learn more

* Apple: [About Lockdown Mode](https://support.apple.com/en-us/105120)

