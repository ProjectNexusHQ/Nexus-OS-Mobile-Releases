# Nexus OS Mobile

Install Nexus OS on iPhone, iPad, or Android. The mobile app includes its own Nexus map, account settings, The Lab, and on-device files. Link Desktop Chats if you want to continue conversations from Windows.

[Download Android APK](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-Android.apk) · [Download iPhone and iPad IPA](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-iOS.ipa) · [AltStore setup](#install-on-iphone-or-ipad) · [Mobile Latest](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest)

<a name="iphone-ipad-and-duo"></a>

Mobile follows the Windows feature baseline and has its own version number. Open **Account → Version & Updates** to see both versions on your device. Use Mobile Latest for the current install files and **Patch Notes** for earlier changes.

## Install on iPhone or iPad

Use iOS or iPadOS 16.4 or later.

1. Set up **AltStore Classic** on your device if you do not already have it. Follow AltStore’s setup steps for your computer. [Windows setup](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) · [Mac setup](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)
2. In AltStore Classic, open **Browse → Sources → +** and add the Nexus OS source URL below.

   ~~~text
   https://raw.githubusercontent.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/main/source.json
   ~~~

3. Open the Nexus OS source, select **Nexus OS**, and install it. Complete any signing prompts in AltStore and then open **Nexus OS** from your Home Screen.
4. To update, open **AltStore Classic → My Apps** and choose the Nexus OS update when it appears. Use **Refresh All** when AltStore shows that your apps are due for a signing refresh. Keep AltServer running on the same Wi-Fi network or connect your device to it by USB. [AltStore Classic help](https://faq.altstore.io/altstore-classic/your-altstore) · [AltServer setup and refresh](https://faq.altstore.io/altstore-classic/altserver)

### Install the IPA from Files

1. Download the latest IPA and save it to **Files**. [Download the latest IPA](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-iOS.ipa)
2. Open **AltStore Classic → My Apps → +** and select the saved file. Complete any signing prompts.
3. Open **Nexus OS** from the Home Screen. Add the Nexus OS source in AltStore so you can get future releases there.

## Install on Android

Use an Android phone or tablet running a 64-bit version of Android 7.0 or later. This includes Surface Duo.

1. Download **Nexus-OS-Android.apk** on your Android phone or tablet. If you use Downloader, enter **7593908** to reach the same APK. [Latest signed APK](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-Android.apk) · [Downloader link](https://aftv.news/7593908)
2. Open the downloaded APK. If Android asks, allow installs from the browser, file manager, or Downloader app that opened the file, then return to the installer and tap **Install**.
3. Open **Nexus OS** from your app list. To update, use **Account → Version & Updates → Check for Nexus OS Updates**, then select **Download Nexus OS for Android**. Open the APK and update over your existing installation.

## Sign in and set up your workspace

1. Open **Nexus OS**, select **Sign In to Nexus OS**, and enter your existing NOS email and password. Choose **Remember me** on your own device to save your sign-in. Use **Forget saved sign-in** when you want to clear it.
2. To look around before signing in, select **Try Preview** for the bundled town and sample chats.
3. After signing in, open **Nexus → Team**, enter your personal Nexus invitation, and tap **Load roster**. Your invitation is saved on the device. Use **Share Status** to choose whether to share your status and see teammates who share theirs.
4. Open **Bounty Board** to review Inbox or work on team Ideas and Quests. To share skill instructions, open **More → Skill Tree → Team Skills → Add Skill**.
5. Open **Account** at the top of the workspace, or use **More → Account & Updates**. **Patch Notes** opens the version history. The latest entry starts expanded and **Expand All** and **Collapse All** control the full list. **Personal Appearance** lets you change your name, photo, and app logo. Choose one of the starter themes, then use **Add Theme** or **Copy Theme** to save your own colours and logo font.

## Link your existing Windows chats

1. Get the private HTTPS address and pairing token for your own Windows NOS chat connection from the person who set it up.
2. Connect to the private network that address uses, such as Tailscale, and make sure your Windows NOS connection is running.
3. After signing in on mobile, open **Account → Desktop Chats**. Enter the address and token, then choose **Link Desktop Chats**.
4. Open **Chats** to pick a conversation. When your link is reachable, Nexus OS opens your default agent’s main chat at startup. Use **Account → Show Startup Chat Cover** to choose whether the welcome cover appears.
5. If the private connection drops, reconnect it and reopen or refresh the chat. The Nexus map, local files, and The Lab also work on their own. Select **Disconnect Chats** under **Desktop Chats** to disconnect the link.

Tap the usage ring next to Account to view Codex quota from your linked desktop.

## Use files and The Lab

1. For on-device notes and files, open **More → Vault**. Choose **New Note** to write a note or **Import File** to copy in a file. Use **Save Note** when you finish editing.
2. Open **More → Artifacts** to find or import other files on this device.
3. Open **More → The Lab** to use the bundled mobile Lab.

## Get help

For a setup or update issue, include your device, iOS or Android version, NOS version, and the exact message in a report. Keep sign-in details, pairing tokens, and invitations private. [Open a setup issue in Nexus OS](https://github.com/ProjectNexusHQ/Nexus-OS/issues/new/choose)

## Windows and Local Preview

Use the Windows NOS guide for desktop installation, the Local Preview build, and the team release review. The Windows repository requires Project Nexus GitHub access. [Nexus OS Windows guide](https://github.com/ProjectNexusHQ/Nexus-OS#readme)

Release maintainers can follow the paired iOS and Android publishing steps in the private team guide. [Mobile release guide](https://github.com/ProjectNexusHQ/Nexus-OS/blob/main/docs/development.md#release-a-mobile-update)
