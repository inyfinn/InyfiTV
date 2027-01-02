### Privacy policy ###

**Last updated:** January 2, 2027

This policy describes how **InyfiTV** (“the application”) handles information. The application is a private build of open-source software; its license is in `LICENSE.md`. The source code is kept in a private repository, releases are published at https://github.com/inyfinn/InyfiTV.

---

#### Information the application collects ####

InyfiTV does not require an account with the app publisher. The following features involve personal information or external services.

#### Reader, paired devices and optional services ####

- Local chapters, reading progress, search history and preferences are stored on your device. Online searches and remote chapter requests send the requested query or URL to the selected sources. Local recognition and translation may require downloads of language resources.
- Connecting a library sends the address check, then the credentials you enter, to the HTTPS server you choose. The app keeps the server and its device grant locally. Reader links can grant access to your library. Keep them private. Sign out while connected to revoke the device. If a device is lost, revoke its access on your server.
- Enabling a reader profile for a paired TV shares reading preferences and service addresses. Saving a backup sends those fields to the connected library. The reader profile excludes sign-in secrets, bridge keys and display brightness. Review addresses before connecting. Password synchronization for browser sites is a separate choice.
- If you connect a personal translation gateway, the app sends recognized text, nearby lines, language and title context to that gateway when you request translation. Its operator and selected model provider process the content according to their terms. A separate server integration may process complete uploaded chapters or images. Check the operator, costs and retention policy before using it. The optional connection test sends a sample text. The personal gateway credential remains in the current page session.
- The app can copy the chosen connector address to the device clipboard on request. Check that you trust the destination before approving a connection. Deleting the app does not remove copies stored on your server, on paired devices or with service providers.

- In chat mode, you decide when to copy a batch of recognized dialogue to your system clipboard and paste it into ChatGPT or Claude. The reader opens the provider’s website without putting dialogue in the URL. Pasted replies are checked against the batch ID and line count before placement. Clipboard history and browser sessions are controlled by your device and browser.
- Direct API mode is optional. The Android dialog accepts a provider API key for the current app session. It requests the model list from the selected provider. With your confirmation it sends dialogue, title, source language and nearby text directly to OpenAI or Anthropic for translation. The provider may retain the request under its policies and bill your API account. Disconnect to clear the app’s active configuration. Revoke a key with its provider if necessary.
- Optional WebDAV backup connects to your chosen HTTPS folder and may create an empty InyfiTV-profile.json when connecting. Saving a backup sends reading preferences only. It excludes server addresses, account information, history, chapters and credentials. WebDAV credentials are used in memory in the current app session. Nextcloud sign-in can open your own server’s browser authorization page. Disconnecting locally does not remove a server file or revoke a Nextcloud app password. Manage access in the provider’s security settings.
- Server setup can copy a command containing the chosen local account name or server domain. Running it on your server downloads a versioned package and dependencies, verifies the package digest and generates credentials on that server. A personal MCP gateway can grant a supported chat client access to its own translation queue after your approval. The optional built-in authorization service keeps grants and queued work in memory. Restarting it clears both. Browser login, chat subscriptions, model APIs and gateway authorization are separate.

#### Websites you visit ####

InyfiTV is a **web browser**. When you browse the internet:

- **Websites, networks, and services you use** may collect, store, and process data according to **their own** privacy policies and practices.
- **Your device, ISP, DNS provider, and other intermediaries** may see network activity when you load pages or use online services.
- **Using the web can be risky.** You may expose passwords, payment details, location, or other sensitive information if you enter them on untrusted sites or over insecure connections.

You are responsible for choosing which sites you trust and what information you share online.

#### Search suggestions ####

While you type in the address bar, the application sends the typed text to the **search engine chosen in the settings** (Google by default) and shows the searches it suggests. These requests go **from your device directly to the search engine**, not to us, and are handled under that search engine’s privacy policy. The application sends them **without cookies**, so they are not tied to an account you are signed in to; the search engine still sees your network address.

- Text that looks like a **web address** is not sent.
- Nothing is sent in **incognito mode**.
- You can turn this off: **Settings → Search and home page → Search suggestions**.

#### Updates and filter lists ####

- **Update check.** The application asks `raw.githubusercontent.com` (GitHub) for the file `latest_version.json` of the repository https://github.com/inyfinn/InyfiTV, and downloads a new version from GitHub releases when you accept it. GitHub sees your network address. You can turn the check off: **Settings → About → Auto check for updates**.
- **Ad blocking lists.** The lists of the ad blocker are downloaded from the sites that publish them (for example `easylist.to`, `ublockorigin.github.io`, `filters.adtidy.org`, GitHub). Those sites see your network address. Nothing about the pages you visit is sent to them.

#### Typing and sending from a phone ####

The screen **Phone** (the phone button of the TV bar, of text fields and of the start screen) shows a QR code. A phone that scans it opens a page **served by the TV itself** in your home network; from it you type into the fields of the TV, fill a login form, and send addresses and files. **Nothing of it goes through the internet or through any server**: the phone and the TV talk to each other directly, and they must be on the same home network.

- **Passwords travel encrypted, the rest does not.** The connection is plain HTTP inside your home network. A phone that **scanned the QR code** encrypts passwords (AES-256-GCM) with a second key of the QR code that never goes over the network, so another device on the network that captures the traffic cannot read them. A browser connected with the **6-digit code** can type, but cannot send passwords. Everything else you type and send (texts, addresses, files, bookmarks files) still travels **unencrypted**, so another device on the same network could read it. Use it only on a home network you trust.
- The TV answers only devices of the local network, and only those that know the random key of the QR code; after many wrong keys it stops answering that device for a while. While **Remember paired phones** is on (the default, in **Settings → Logowanie i zakładki → Telefon**), the TV keeps both keys of the QR code so a phone paired once keeps working after the app restarts: they are saved encrypted with a key of the Android Keystore of the TV, in its private storage, and are **not included in backups or device transfers**. **New link** makes new keys, so every phone paired before stops working; turned off, the keys live in memory only and change each time the app starts. The TV listens for the phone only while InyfiTV is open on the screen, never in the background.
- The TV **does not save** what you type and does not write it to its logs. Files you send are saved in its downloads.
- **Zapisać hasło?** After a login worked on the TV with a password that came from the phone (the **Logowanie** tab, or typed on **Klawiatura** into a password field), the TV asks whether to keep it: **Zapisz** keeps it in the encrypted vault described below, **Nie teraz** keeps nothing, **Nigdy dla tej strony** never asks again for that site. Until you answer, the password stays in memory only.
- The TV remembers, in its private storage (not in backups), the sites you chose **Nigdy** for and the sites it logged into with a saved password, so it can tell you when such a session ended and log in again with one press of OK. Deleting the saved passwords stops that.

#### Logging in on the phone (InyfiTV on the phone) ####

**Zaloguj na telefonie** in InyfiTV on a phone logs you into a site of the TV in the phone app, where the password manager of your phone can fill the form; the TV then logs in by itself.

- The app pairs with the TV once, by scanning its QR code with the camera (asked for when the scanner opens), or by **Otwórz w aplikacji InyfiTV** on the phone page of the TV. It keeps the address of the TV and the keys of the QR code in its private storage, not in backups; they give no password.
- The phone reads the login form of the page **only in the tab opened for it, only in the page itself** (not in frames), when you send the form, and keeps it **in memory only**. Only after the login worked (the page that follows has no login form) does it ask **Wysłać to logowanie na telewizor?**; a failed login is never offered.
- **Wyślij** sends the address of the page, the user name and the password to the TV, encrypted as above; the TV saves them in its encrypted vault and logs in itself, with its own session. **No cookies or sessions are copied between the devices.** **Nie**, or no answer, sends nothing. The phone keeps nothing of the login afterwards (the phone's own browser session of that site stays on the phone, as in any browser).
- To offer where to log in, the TV sends the phone the page it shows (when it has a login form) and the tiles of its start page, encrypted.
- **Udostępnij → InyfiTV** (sharing a page from another app): the address and the title of the page go to the TV, unencrypted like the links of the phone page, only when you choose **Otwórz na telewizorze** or **Dodaj kafelek na telewizorze**. **Otwórz tutaj** sends nothing.

#### Passwords you move from another browser ####

**Settings → Logowanie i zakładki → Z pliku (zaawansowane)** brings bookmarks and passwords from another browser. No app can read another browser's data on Android, so you export them yourself (an HTML file of bookmarks, a CSV file of passwords) and choose the file on the phone page of the TV.

- The **CSV file is read on the phone only**; it is never sent. Only the passwords you tick go to the TV, encrypted as above. The page reminds you to delete the CSV file afterwards: it holds all your passwords unencrypted.
- **The TV saves the passwords you moved**, encrypted with a key of the Android Keystore of the TV that cannot be read out of it, in the application's private storage. They are **not included in backups or device transfers** and are never written to logs.
- A saved password is filled in only on an **https** page of the **same site** it was saved for, only into the form of the page itself (never into a frame of another site), and only after you choose it (the menu of the page or **Zaloguj** on the phone). The TV never sends a saved password to the phone.
- You can delete them one by one or all at once in **Settings → Logowanie i zakładki → Zapisane hasła**. Uninstalling the application or clearing its data deletes them too.
- To show which passwords fit, the TV sends the phone the sites of its bookmarks and history, encrypted; the bookmarks file you send is imported into a new folder of bookmarks.

#### Incognito mode ####

The application offers an **incognito** mode that provides a **temporary, isolated space** for **local site data** (such as cookies and storage used by websites while that mode is active). That local data is intended to be **removed when you leave incognito mode**.

**Incognito mode does not guarantee anonymity or privacy.** It does not hide your activity from websites, your network operator, or other parties that may observe traffic. It is not a substitute for careful behavior on the web.

#### Children ####

The application does not knowingly collect personal information from children. Parents and guardians should supervise minors’ use of any web browser.

#### Changes to this policy ####

This policy may be updated from time to time. The **“Last updated”** date at the top will change when it is. Continued use of the application after changes means you accept the revised policy.

#### Contact ####

For privacy-related questions, open an issue at https://github.com/inyfinn/InyfiTV or write to the owner of the `inyfinn` GitHub account.

---

*This document is provided for transparency. It is not legal advice.*
