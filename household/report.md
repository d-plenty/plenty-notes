# Household check: org.plentysoftware.notes.debug

## Problems

- The Plenty Connect app didn't join the test household
- Fresh install: 1 things from Declan's old phone didn't come back (still on the old phone's name: the app doesn't take them over with ConnectRestore yet)
- Reinstall: the new install didn't get a device of its own (it would write over the old install's things)
- Leave and join again: no "Disconnect this app" on the Plenty Connect page

## Plenty Connect app first


![Plenty Connect app: didn't join](shots/001-plenty-connect-app-didn-t-join.png)  
Plenty Connect app: didn't join


## light


![light: first open 1](shots/002-light-first-open-1.png)  
light: first open 1

![light: first open 2](shots/003-light-first-open-2.png)  
light: first open 2

![light: first open 3](shots/004-light-first-open-3.png)  
light: first open 3

![light: first open 4](shots/005-light-first-open-4.png)  
light: first open 4

![light: first open 5](shots/006-light-first-open-5.png)  
light: first open 5

![light: first open 6](shots/007-light-first-open-6.png)  
light: first open 6

![light: first open 7](shots/008-light-first-open-7.png)  
light: first open 7

![light: main screen](shots/009-light-main-screen.png)  
light: main screen

![light: tab New note](shots/010-light-tab-new-note.png)  
light: tab New note

![light: tab Notes, tab 1 of 3](shots/011-light-tab-notes-tab-1-of-3.png)  
light: tab Notes, tab 1 of 3

![light: tab Folders, tab 2 of 3](shots/012-light-tab-folders-tab-2-of-3.png)  
light: tab Folders, tab 2 of 3

![light: tab Tags, tab 3 of 3](shots/013-light-tab-tags-tab-3-of-3.png)  
light: tab Tags, tab 3 of 3

![light: top bar Show formatted](shots/014-light-top-bar-show-formatted.png)  
light: top bar Show formatted

![light: top bar Pin](shots/015-light-top-bar-pin.png)  
light: top bar Pin

![light: settings](shots/016-light-settings.png)  
light: settings

![Settings > Notes folder, Inside Plenty Notes](shots/017-settings-notes-folder-inside-plenty-notes.png)  
Settings > Notes folder, Inside Plenty Notes

- Settings > Notes folder, Inside Plenty Notes: opened a new screen or dialog


## Scenarios (checked on the server)


- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_vWsd_sqa.", "removed", null], ["Work phone", "dev_htdt0UEr.", "on", null]], "records": {"notes": {"dev_htdt0UEr.": 1, "dev_vWsd_sqa.": 1}}}

![reinstalled: first open 1](shots/018-reinstalled-first-open-1.png)  
reinstalled: first open 1

![reinstalled: first open 2](shots/019-reinstalled-first-open-2.png)  
reinstalled: first open 2

![reinstalled: first open 3](shots/020-reinstalled-first-open-3.png)  
reinstalled: first open 3

![reinstalled: first open 4](shots/021-reinstalled-first-open-4.png)  
reinstalled: first open 4

- uninstalled and installed again: {"devices": [["Old Pixel", "dev_vWsd_sqa.", "removed", null], ["Work phone", "dev_htdt0UEr.", "on", null]], "records": {"notes": {"dev_htdt0UEr.": 1, "dev_vWsd_sqa.": 1}}}

![reinstalled: main screen](shots/022-reinstalled-main-screen.png)  
reinstalled: main screen
# The test household

- Declan (admin): the app on the emulator joins as him.
- Sam: shares a calendar (Sam's footy), a note (Holiday ideas) and a list (Camping gear) with Declan, can edit;
  keeps a diary note and a text to himself (Declan must not see them).
- The household: Family calendar (with Dinner at Nan's), School terms (a calendar link, from the server),
  Groceries list, a Wi-Fi note (view only), Aunty May (a family contact), a library card in Wallet.
- Declan's old phone (removed from the server): one of each thing for every app, "From your old phone (…)". They must come back.
- Declan's work phone (still on the server): one of each, "From your other phone (…)". They stay that phone's.

## Server log
```
plenty-connect: not set up yet. Open the web page and use this setup code: TEST-HOUS-EHLD
Plenty Connect 0.11.1 on port 8787, data in /tmp/household-5ee5DN
```
