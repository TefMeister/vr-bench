# VR Bench

VR Bench plays a VR game for you, so a game can be tested and learned without anyone wearing a headset.
It is the layer half of the VR Bench feature of the Lanes plugin (https://github.com/TefMeister/lanes-plugin):
a small OpenXR layer that sits between a game and the OpenXR runtime and gives the game pretend hands,
buttons and sticks read from a file. The plugin's tools write that file, and so can drive a game in the
background while you get on with something else.

When a real headset is worn, the same layer adds one thing: a button chord (both grips and the left
trigger, held) that marks "look at this" and records where the hand or the gun was pointing.

Status (2026-12-25): in regular use. The Lanes plugin drives it (`/lanes:bench`), and our VR mods are tested with it on
the pretend headset. The layer's newest build is on the Releases page (0.1.3: pretend hands, buttons and sticks from
the file, a log line per hand saying why it is or is not moved, the bare controller paths some games bind, such as
Resident Evil Village's, and since 0.1.3 the left X and Y also on a real headset whose controllers are asleep; nothing
switched on by installing). The "look at this" chord is still to come. The
layer does nothing on its own: it needs the plugin.


Description


- Pretend hands: the game's grip and aim poses come from the file, in the room's own space, so a test
  can hold a controller exactly here and check what the game draws.
- Pretend buttons, triggers and sticks: trigger, squeeze, thumbstick or trackpad, A/B/X/Y, menu and the
  stick click, each either set, added on top of the real controller, or passed through untouched.
- Anything the file does not mention is passed through to the runtime unchanged.
- The "look at this" chord for a worn headset, with a short haptic pulse as the receipt.
- Works with the OpenXR Simulator (no headset) and with a real headset, 64-bit and 32-bit games.


What it never does


- It is off unless the plugin switches it on for one run, and it is switched off again after.
- Installing it registers nothing with OpenXR; the plugin registers it per run, only for the game's bitness.
- It never sends anything anywhere, and it never writes anything but its own log and the files you ask for.
- It never records names, paths or anything about the person at the PC.


Installation instructions


The plugin installs VR Bench for you. During Lanes setup, and at each Lanes update, the OpenXR Simulator is
offered in three ways:

STEP 1 - Choose during Lanes setup or update

1.1  OpenXR Simulator (webhead2oo9's fork, which also runs 32-bit games) together with VR Bench.
     Pick this to let the plugin test games for you.

1.2  OpenXR Simulator, webhead2oo9's fork only. No VR Bench.

1.3  OpenXR Simulator, elliotttate's original, 64-bit games only. No VR Bench.

STEP 2 - By hand, if you build it yourself

2.1  Run build.bat (needs Visual Studio 2022 Build Tools with C++). It builds the layer, 64-bit and 32-bit,
     and runs the tests.

2.2  Run install.ps1. It copies the layer into your local programs folder and writes its manifests. It
     registers nothing; the plugin does that per run.


"Unknown Publisher" and "Do you want to run this?"


VR Bench is not signed with a paid certificate, so Windows may call it "Unknown Publisher", and PowerShell may ask
before it runs install.ps1 from a downloaded zip. That is expected for a small free tool and it is safe to go on:
choose Run (or right-click the zip, Properties, tick Unblock, then unzip again). Each release lists the files'
SHA256 fingerprints in SHA256SUMS.txt if you want to check your download is the one published here.


Taking it off


VR Bench registers nothing when it is installed, and the plugin takes its OpenXR entry away again after every run,
so removing it is deleting two folders:

STEP 1 - Close any VR game and the OpenXR Simulator.

STEP 2 - Delete these two folders (paste each into the Explorer address bar):

2.1  %LOCALAPPDATA%\Programs\VRBench   (the layer itself)

2.2  %LOCALAPPDATA%\VRBench   (its log, its on/off switch and the input file the plugin writes)

STEP 3 - Only if a run was cut off by a crash: open regedit, go to
     HKEY_CURRENT_USER\Software\Khronos\OpenXR\1\ApiLayers\Implicit and delete any value whose name ends in
     vrbench_layer.json or vrbench_layer32.json. Nothing else of VR Bench's is anywhere on the PC.


Requirements


- Windows 10 or 11.
- An OpenXR runtime: the OpenXR Simulator (webhead2oo9's fork for 32-bit games) or a real headset's runtime.
- The Lanes plugin, which does the driving.


Shout outs


VR Bench is made with the knowledge gained from using elliotttate's tools, above all his OpenXR Simulator
(https://github.com/elliotttate/OpenXR-Simulator). See CREDITS.md for everyone else. If you should be credited here and are not, open an issue on GitHub and we will fix it as soon as we can.


Licence


MIT, see LICENSE. The OpenXR headers in third_party/openxr are Khronos's (Apache-2.0 OR MIT).
