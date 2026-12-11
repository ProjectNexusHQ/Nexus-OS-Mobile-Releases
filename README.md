# Nexus OS Mobile

Install Nexus OS on iPhone, iPad, or Android. The mobile app includes its own Nexus map, account settings, The Lab, and on-device files. Link Desktop Chats if you want to continue conversations from Windows.

[Download Android APK](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-Android.apk) · [Download iPhone and iPad IPA](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-iOS.ipa) · [AltStore setup](#install-on-iphone-or-ipad) · [Mobile Latest](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest)

## Install on iPhone or iPad

Use iOS or iPadOS 16.4 or later.

1. Set up **AltStore Classic** on your device if you do not already have it. Follow AltStore’s setup steps for your computer. [Windows setup](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) · [Mac setup](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)
2. Open **AltStore Classic → Sources → +** and add the Nexus OS source URL below.

   ~~~text
   https://raw.githubusercontent.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/main/source.json
   ~~~

3. Open the Nexus OS source, select **Nexus OS**, and install it. Complete any signing prompts in AltStore and then open **Nexus OS** from your Home Screen.
4. For updates, use **AltStore Classic → My Apps**. Use **Refresh All** when AltStore shows that your installed apps are due for a refresh. [AltStore Classic help](https://faq.altstore.io/altstore-classic/your-altstore)

To install from a file, download the IPA to **Files**, then use **AltStore Classic → My Apps → +** and select it. Add the source to get future updates in AltStore. [Download the latest IPA](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-iOS.ipa)

## Install on Android

Use a 64-bit Android phone or tablet running Android 7.0 or later.

1. Download **Nexus-OS-Android.apk** on your Android phone or tablet. If you use Downloader, enter **7593908** to reach the same APK. [Latest signed APK](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-Android.apk) · [Downloader link](https://aftv.news/7593908)
2. Open the downloaded APK. If Android asks, allow installs from the browser, file manager, or Downloader app that opened the file, then return to the installer and tap **Install**.
3. Open **Nexus OS** from your app list. For an update, install the latest signed APK over your existing copy.

## Sign in and set up your workspace

1. Open **Nexus OS**, select **Sign In to Nexus OS**, and enter your existing NOS email and password. Choose **Remember me** on your own device to save your sign-in. Use **Forget saved sign-in** when you want to clear it.
2. To look around before signing in, select **Try Preview** for the bundled town and sample chats.
3. After signing in, open **Nexus → Team**, enter your personal Nexus invitation, and tap **Load roster**. Your invitation is saved on the device. Use **Share Status** to choose whether to share your status and see teammates who share theirs.
4. Open **Bounty Board** to review Inbox or work on team Ideas and Quests. To share skill instructions, open **More → Skill Tree → Team Skills → Add Skill**.
5. Open **More → Account & Updates** to see your mobile version and Windows baseline, open **Patch Notes**, or change **Personal Appearance**. Mobile has its own version number. Use the same menu to check the version you have installed.

## Link your existing Windows chats

1. Get the private HTTPS address and pairing token for your own Windows NOS chat connection from the person who set it up.
2. Connect to the private network that address uses, such as Tailscale, and make sure your Windows NOS connection is running.
3. On mobile, open **More → Account & Updates → Desktop Chats**. Enter the address and token, then choose **Link Desktop Chats**.
4. Open **Chats** and pick an existing agent conversation. If the private connection drops, reconnect it and reopen or refresh the chat. The Nexus map, local files, and The Lab can open from the app without Desktop Chats.

## Windows and Local Preview

Use the Windows NOS guide for desktop installation, the Local Preview build, and the team release review. The Windows repository requires Project Nexus GitHub access. [Nexus OS Windows guide](https://github.com/ProjectNexusHQ/Nexus-OS#readme)

Release maintainers can follow the paired iOS and Android publishing steps in the private team guide. [Mobile release guide](https://github.com/ProjectNexusHQ/Nexus-OS/blob/main/docs/development.md#release-a-mobile-update)
