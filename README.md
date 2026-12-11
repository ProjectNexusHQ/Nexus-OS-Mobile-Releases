# Nexus OS Mobile

Install Nexus OS on iPhone, iPad, or Android. The mobile app includes its own Nexus map, account settings, The Lab, and on-device files. Link Desktop Chats if you want to continue conversations from Windows.

[Download Android APK](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-Android.apk) · [Download iPhone and iPad IPA](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-iOS.ipa) · [AltStore setup](#install-on-iphone-or-ipad) · [Mobile Latest](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest)

<a name="iphone-ipad-and-duo"></a>

Mobile 1.1.0 uses the signed Desktop 2.3.0 baseline. Version & Updates shows both versions.

## Install on iPhone or iPad

Use iOS or iPadOS 16.4 or later.

1. Set up **AltStore Classic** on your device if you do not already have it. Follow AltStore’s setup steps for your computer. [Windows setup](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) · [Mac setup](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos)
2. Open **AltStore Classic → Sources → +** and add the Nexus OS source URL below.

   ~~~text
   https://raw.githubusercontent.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/main/source.json
   ~~~

3. Open the Nexus OS source, select **Nexus OS**, and install it. Complete any signing prompts in AltStore and then open **Nexus OS** from your Home Screen.
4. For releases, open **AltStore Classic → My Apps** and choose the Nexus OS update when it appears. For signing refreshes, use **Refresh All** when AltStore shows that your installed apps are due. [AltStore Classic help](https://faq.altstore.io/altstore-classic/your-altstore)

### Install the IPA from Files

1. Download the latest IPA and save it to **Files**. [Download the latest IPA](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-iOS.ipa)
2. Open **AltStore Classic → My Apps → +** and select the saved file. Complete any signing prompts.
3. Open **Nexus OS** from the Home Screen. Add the Nexus OS source in AltStore so you can get future releases there.

## Install on Android

Use a 64-bit Android phone or tablet running Android 7.0 or later.

1. Download **Nexus-OS-Android.apk** on your Android phone or tablet. If you use Downloader, enter **7593908** to reach the same APK. [Latest signed APK](https://github.com/ProjectNexusHQ/Nexus-OS-Mobile-Releases/releases/latest/download/Nexus-OS-Android.apk) · [Downloader link](https://aftv.news/7593908)
2. Open the downloaded APK. If Android asks, allow installs from the browser, file manager, or Downloader app that opened the file, then return to the installer and tap **Install**.
3. Open **Nexus OS** from your app list. To update later, follow the same steps over your existing installation. Use **More → Account & Updates → Check Again** to check the current Android release.

## Sign in and set up your workspace

1. Open **Nexus OS**, select **Sign In to Nexus OS**, and enter your existing NOS email and password. Choose **Remember me** on your own device to save your sign-in. Use **Forget saved sign-in** when you want to clear it.
2. To look around before signing in, select **Try Preview** for the bundled town and sample chats.
3. After signing in, open **Nexus → Team**, enter your personal Nexus invitation, and tap **Load roster**. Your invitation is saved on the device. Use **Share Status** to choose whether to share your status and see teammates who share theirs.
4. Open **Bounty Board** to review Inbox or work on team Ideas and Quests. To share skill instructions, open **More → Skill Tree → Team Skills → Add Skill**.
5. Open **More → Account & Updates**. **Version & Updates** shows the installed mobile version and its Windows baseline. Open **Patch Notes** for the version history or **Personal Appearance** for your name, photo and logo. Choose, create or copy a theme with its own colours and logo font.

## Link your existing Windows chats

1. Get the private HTTPS address and pairing token for your own Windows NOS chat connection from the person who set it up.
2. Connect to the private network that address uses, such as Tailscale, and make sure your Windows NOS connection is running.
3. On mobile, open **More → Account & Updates → Desktop Chats**. Enter the address and token, then choose **Link Desktop Chats**.
4. Open **Chats** and select an existing agent conversation. Use **Show Startup Chat Cover** in **More → Account & Updates** to choose whether you see the cover when opening your default chat.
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
