VideoHub Snapshot

VideoHub Snapshot is a software utility that lets you save and recall the routing and labels on Blackmagic Videohub routers. It runs on both Mac and PC. You can set up your router the way you need it for a show, a room or a client, save it as a preset, and load it back later instead of re-patching every output by hand.

It's made for broadcast, live production and AV teams who change their router between shows, rooms or clients and want a quick way to get back to a known setup.

This project is not affiliated with Blackmagic Design.

Links to the latest Mac and PC version can be found here https://github.com/LumaDetroit/VideoHub_Snapshot/releases/latest

What it can do

Connecting to your router

The software finds the Videohub routers on your network and lists them in a dropdown at the top of the window. If your router isn't found, you can connect to it by its IP address. When you open the software it reconnects to the router you used last time, even if its IP address has changed. If there is only one router on the network, it connects to it automatically.

Routing mode

Routing mode shows every output and the source it's on, using the names set on the router. Click an output to pick a new source. Nothing is sent to the router until you press Apply Routing, and any change that hasn't been sent yet pulses red so you can see what's about to change. Cancel puts everything back the way the router has it. If someone changes the routing from another control panel, the software picks that up too.

Safe

Every output has a Safe checkbox. A safed output can't be changed by clicking it, loading a preset or pressing Apply, so you can lock down program feeds, recorders or anything else that needs to stay put. Or its a great way to mask off presets that you know will make changes you don't want.

Presets

You can save the routing of the whole router, or only the outputs you pick, as a preset and load it back later. When you load a preset you can see what's going to change before you apply it. Presets can be saved anywhere on your computer, including USB drives and shared or cloud folders. The Recent button gives you quick access to the presets you used last, and you get a warning before a preset is overwritten.

Safe presets

Safe presets save which outputs have Safe turned on, so you can load a different set of locked outputs.

Label mode

Label mode lets you rename every input and output on the router. Outputs are on the left and inputs on the right, with a divider every 10 so long lists are easy to follow. The two lists can scroll together or separately. Renamed labels pulse red until you press Apply Labels, and Cancel puts them all back. Label sets can be saved and loaded the same way as presets, and they can also be made in a spreadsheet.

Different router sizes

Presets and label sets made on a bigger router can be loaded on a smaller one, and the other way around. The software only loads what fits, tells you what was skipped or left alone, and doesn't change anything on the router until you apply.

Getting started

1. Download the version for your computer from the latest release.
2. Make sure the computer is on the same network as your Videohub.
3. Open VideoHub Snapshot and pick your router from the dropdown at the top, or choose Manual IP from the same dropdown.
4. Make your changes, press Apply, and save a preset once the router is set up the way you want it.

On a Mac, right-click the app and choose Open the first time, and allow local network access if it asks.

Please test the software with your own system before using it on a live show.

License

Freeware. Free to use and share unchanged, but not for sale. Provided as is, with no warranty. See LICENSE.txt for the full terms.

Blackmagic Design, Videohub and related product names are trademarks of Blackmagic Design Pty Ltd. They are used here only to describe compatibility.

Developed by Luma Detroit · Donate
