# MAC Scout release notes

Every version of MAC Scout and what changed. Download the latest: [MacScout.exe](https://github.com/Dialsoft/macscout-releases/raw/main/MacScout.exe)

## 1.9.3

- Much faster ARP scans. Instead of asking each address for its MAC one at a time (and waiting 1-3 seconds on every empty address), MAC Scout now wakes the whole range at once with a quick sweep - a tiny UDP packet and a ping to every address - and reads the MAC addresses straight from Windows' own ARP table. Devices that ignore pings are found too, because every device answers ARP. A typical /24 store network now takes about 2 seconds instead of a minute or more; a second sweep round catches devices that were asleep.
- **New Preferences tab "ARP speed":** Quick (the new default), Quick then check every other address one by one (devices appear at once, as thorough as before), or Classic (the old way). You can also set the number of sweep rounds, how long each ping waits and how many addresses are pinged at once. Changes apply to the next scan.
- Entries Windows has marked stale are not trusted, so a device switched off a while ago doesn't show up as present.

## 1.9.2

- Import comments now shows the date of the comment file. If there are several copies of mac_comments.txt on the PC (old versions, backups), they are all listed newest first, each with the date it was last changed, how many comments it holds and its folder, so you can pick the right one. The start-up offer says how many copies were found and uses the newest.

## 1.9.1

- **Import comments (File menu, or Tools > Import comments):** bring in the device comments you typed over the years in another MAC address tool. Choose its mac_comments.txt (one "MAC=comment" per line) and MAC Scout lists every comment with what will happen to it - new, already the same, or different from yours - before anything changes. Your own comments are kept unless you tick Replace. They show in the Comment column at every location at once.
- If MAC Scout finds a mac_comments.txt on the PC, it offers once to import it.
- **Export comments:** saves all your comments to a text file in the same "MAC=comment" layout, as a backup or to move them to another PC.

## 1.9.0

- **Identify devices:** after each scan MAC Scout asks every device what it is, using Bonjour (mDNS), UPnP and the device's own web page, and checks which common services answer. New Model column ("HP LaserJet Pro M404dn", "Samsung QN55Q60") and Services column ("Web, Remote Desktop, SSH"); the Type guess uses them too, so printers, cameras and TVs are recognized even without a telling name. Point at a device for what it said about itself.
- **Connect to:** right-click a device to open the services it offers - its web page, Remote Desktop, SSH, telnet, shared folders or FTP. Identify again asks a device once more.
- **Watch mode:** Home > Watch rescans a location every few minutes while MAC Scout is open (5 by default; Preferences > Identify & watch). When a device that has never been seen there joins the network, an alert pops up in the corner of the screen and the taskbar button flashes; click the alert to see the device. A watched tab shows an eye.
- **Timeline:** right-click a device > Timeline shows when it was online and offline over the last day, week, month or 90 days, how many times it dropped off, and when it was last seen, with a green/red bar and a list of every online and offline period. New Last seen column. Every complete scan adds to it; watch mode makes it detailed.
- **Wake-on-LAN:** right-click > Wake up sends the magic packet to wake a sleeping or powered-off computer, even one shown as Not found.
- **New Preferences tab "Identify & watch":** turn identification on or off, choose which ports to check, and set the watch interval. Changes apply at once.

## 1.8.10

- Update checks now always ask the server for the current version file and never use a copy saved on the PC or by a proxy. (Right after a release, GitHub itself can still take up to about 5 minutes to start offering the new version.)

## 1.8.9

- **Fixed:** in the Check for updates window, the "Skip this version" button was cut off and sat lower than the other buttons on screens with larger text (125% scaling and up). It now lines up with Download and install and Close, at full size.

## 1.8.8

- **New installer:** MacScout-Setup.exe installs MAC Scout for your Windows account (no administrator password), with Start menu shortcuts for the program and the user manual, an optional desktop shortcut, and an uninstaller in Settings > Apps. Uninstalling keeps your locations and history unless you choose to delete them. The portable MacScout.exe is still available for USB sticks and customer PCs.
- Installed copies keep the version shown in Settings > Apps up to date after updating themselves.
- New user manual (27 pages) covering the installer, searching the list, the This computer box, automatic updates, sharing and proxy ARP. Also on the download page, with the explainer video.

## 1.8.7

- **American spelling throughout:** color, gray, license, center, favorite, canceled and so on, in every window, tooltip, message, the release notes, the user manual and the credits page.

## 1.8.6

- **This computer:** a new box under Method shows the computer MAC Scout runs on - the network interface in use (Ethernet or Wi-Fi, with link speed), its IP address and subnet (DHCP or static), MAC address, default gateway and DNS servers. Click any value to copy it; hover for every detail including other connected adapters; right-click to copy everything. It updates by itself when the network changes (cable unplugged, Wi-Fi switched, VPN connected).

## 1.8.5

- **Search is now always there:** a search box sits above the device list. Type part of a name, IP address or MAC address and the list shrinks as you type; MAC addresses match in any format (5c3a, 5C-3A-45, 5c:3a:45). It searches every column by default, or pick one column next to it.
- Shows how many devices match ("3 of 19 devices"), and when other location tabs also have matches it says so ("Also in: Store B (2)") - click to jump to that tab with the same search.
- **Fixed:** searching for a short piece of a MAC address in another format (like 5c3a for 5C-3A-...) found nothing; MAC searches now match from 2 characters in any format.
- Ctrl+F puts the cursor in the search box; Esc clears it. Find next (F3) still jumps from match to match without hiding the others.

## 1.8.4

- MAC Scout's download page and updates now live on GitHub at github.com/Dialsoft/macscout-releases (like Dialsoft's other tools). Copies set to the old dialsoft.com location switch over by themselves; dialsoft.com/macscout keeps forwarding there, so nothing is missed.
- Share MAC Scout now sends people to the GitHub download page.

## 1.8.3

- **Installs .NET Framework 4.8 for you:** on a computer that doesn't have it (Windows Server 2012 / 2012 R2 come with .NET 4.5), MAC Scout now explains what's missing and offers to download Microsoft's official offline installer (about 112 MB), checks that it is genuinely signed by Microsoft, and installs it (one administrator prompt). When setup needs a restart, MAC Scout asks before restarting Windows and opens again by itself afterwards. Say no, or if anything goes wrong, and it offers Microsoft's download page instead.

## 1.8.2

- The activity log and status bar now say "Found 19 devices" instead of "computers", since MAC Scout finds printers, phones, cameras and everything else too. "Couldn't find MAC address" messages now say the device may be switched off or not answering.

## 1.8.1

- System requirements spelled out everywhere (Help, About box, manual, download page): Windows 10 or 11, or Windows Server 2012 / 2012 R2 or later, with the Microsoft .NET Framework 4.8. Up-to-date Windows 10 and 11 already have it; on Windows Server 2012, 2012 R2, 2016 or Windows 8.1, install it first from https://dotnet.microsoft.com/download/dotnet-framework/net48 (Runtime, Offline installer).
- On a PC without .NET Framework 4.8, a clear message now appears instead of MAC Scout starting and then failing.

## 1.8.0

- **Automatic updates:** MAC Scout now updates itself. It checks dialsoft.com a few seconds after it starts and every 6 hours while open, downloads a new version in the background, checks its SHA-256 fingerprint, and installs it when you close MAC Scout. Or click the status bar to restart into it right away. Settings, locations and notes are kept. Nothing to set up; switch it off in Preferences > Updates if you prefer to install by hand.
- After an update, the status bar says so and links to what's new.
- **Fixed:** a router or firewall doing "proxy ARP" (Cisco does by default) made one MAC address show up on hundreds of IP addresses, each flagged "Same MAC on ... IP addresses" and "IP changed". MAC Scout now keeps the router, leaves the phantom addresses out and explains why in the activity log. Preferences > Scanning can show them again.
- **Share MAC Scout (Help ribbon, File menu or About box):** send someone the download link by e-mail, Gmail, Outlook on the web, Facebook Messenger, WhatsApp, text message (Phone Link), Teams, a Facebook post or LinkedIn. Edit the message first; your name is remembered. Nothing is sent until you press Send.

## 1.7.1

- Credits list tidied up.

## 1.7.0

- Built-in SSH client (Tools > SSH, or right-click a device > Network tools > ssh): password, keyboard-interactive or key-file login, color xterm terminal that resizes with the window, full-screen programs (top, nano, less), copy/paste. The first connection shows the device fingerprint to trust; a changed fingerprint gets a clear warning. User names are remembered per device; passwords are never saved.
- **Choose the browser for web pages:** Preferences > Browser (any installed browser or another program, with optional extra options such as --incognito), or quickly from Open as > Open web pages with.
- **Credits updated:** SSH.NET (MIT) is built in.

## 1.6.2

- **Help > Credits & licenses:** every third-party component, data source and standard MAC Scout uses, with the full license texts. Also linked from the About box.
- Copyright now shown as Dialsoft LLC.
- **Source code:** every file has a header, and classes, methods and the tricky parts (network protocols, terminal, scanner threads) are now commented throughout.

## 1.6.1

- **Ping window redesigned:** status tiles (online / no reply and for how long, last reply, average, packet loss), a reply-time graph with a scale, and a reply list with icons. Options open in a panel under the address bar and apply while pinging.
- **Telnet:** new BBS mode (Type: BBS) - CP437 characters, DOS colors, blinking text, fixed 80 x 25 screen, and ANSI art drawn cell-perfect (blocks, shading and box lines join with no gaps). Tells the BBS it is an ANSI terminal; Enter sends a plain CR. The choice is remembered.
- **Telnet:** box and block characters are drawn the same cell-perfect way in network-device mode too.

## 1.6.0

- **Built-in Ping window:** no command prompt or ping.exe needed. Runs until stopped (or a set count), live reply-time graph, lost replies in red, totals, Copy.
- **Built-in Telnet window:** no telnet.exe needed (it is not installed on Windows by default). VT100 terminal with colors and menus, copy/paste, scroll-back. Clear messages when a port is closed or blocked, so it also works as a port tester (any port).
- Network tools > ping and telnet now open these windows; also on the Tools tab (Built-in > Ping / Telnet). Existing tool lists are updated automatically.

## 1.5.8

- **Admin tools:** Shutdown/Restart and Send message no longer block the main window. With several devices selected, a window opens for each one at the same time (titled with the device name) instead of one after another.

## 1.5.7

- The Adapter column (network card name) now stays hidden until a scan actually finds adapter names - only the WMI and SNMP methods can. It appears by itself after such a scan, in its usual place.

## 1.5.6

- **Fixed:** buttons beside a text box (such as Lookup in the MAC lookup window) sat higher than the box and stuck out past the edge. They now line up exactly.

## 1.5.5

- **New device type window:** shorter label (examples now shown inside the name box), wider window and more room for each icon name.

## 1.5.4

- **Fixed:** small windows (Rename location, Lookup MAC and others) cut off their text and OK/Cancel buttons with larger Windows display scaling or fonts. They now size themselves to fit.

## 1.5.3

- **Problems explained in plain English:** point at a device's Problems cell for what it means and what to do, or right-click > What does this problem mean? to keep it open.
- Pointing at the "N problems" link under Devices found lists which devices have which problem.
- IP conflicts now name the other device, not just its MAC address.

## 1.5.2

- **Fixed:** the Method choices (ARP, Netbios, NET API, WMI, SNMP) could be selected several at once and could not be turned off. Now exactly one is selected; arrow keys move between them.

## 1.5.1

- Tutorial button now always visible at the top right of the ribbon; the tour's last step points to it.
- **Location tabs redesigned:** each tab is a distinct card on a darker band, with a clearer selected tab.
- **Device types:** double-click a device's Type cell (or Home > Device type) to change it.
- Add your own device types with your own icon (Tools > Device types).
- **Type rules:** "every device from this manufacturer is a ..." - teach MAC Scout once and it applies to every location and future scan (Tools > Type rules).
- **New built-in types for dealerships:** card terminal / POS, time clock, key cabinet, door / access control, digital sign, kiosk, scanner, shop / diagnostic equipment.

## 1.5.0

- Guided tour with speech bubbles on first start (Help > Tutorial to run it again; 'Don't show this tour at startup' checkbox).
- **Left column tightened:** the Target and Devices found boxes fit their contents, so Method stays visible in smaller windows.

## 1.4.0

- Print, Print preview and Save as PDF (File menu, Home and Location tabs, Ctrl+P).
- **"First seen" column shown by default:** the date each MAC address was first found at this location.
- Preferences moved to Ctrl+, (Ctrl+P now prints).
- **About:** created by Marc Frega, built with Claude by Anthropic (claude.ai).

## 1.3.2

- The version number is shown in the top menu next to Help (click it for About / Check for updates).

## 1.3.1

- **Fixed:** Start IP showed only ".1" when the program opened (the box was scrolled to the end).
- **Fixed:** the bookmark button next to B and C was cut off on some screens.

## 1.3.0

- Check for updates (Help tab, File menu and About box), with an optional quiet check at start-up.
- **Scan history per location:** compare any two scans (new / gone / changed devices), first and last seen.
- **Problems column:** IP conflicts, cloned or made-up MAC addresses, gateway MAC changes (possible ARP spoofing).
- Device type icons (Microsoft Fluent icons) with manual override.
- Big live "Devices found" counter.
- Layout rebuilt to line up at every Windows display scale.
