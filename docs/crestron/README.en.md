# Crestron Driver Guide

[中文](README.md)

> **Driver version** v1.0 (pre-release, never run on a real processor / player)
> **Processor** Crestron **4-series**
> **Supported MiYue models** (unconfirmed — this repository does not record a verified model
> list; the protocol matches the MiYue Control4 driver and the Home Assistant integration, so
> it should in principle cover the same UPnP/SOAP firmware family)
> **Minimum SIMPL Windows / SIMPL+ version** (unconfirmed — not recorded in the repository)
> **Build environment** `Crestron.SimplSharp.SDK.Library` 2.21.274, .NET 8 SDK or Visual Studio
> 2022 (needed only on the build machine — the processor itself does not need .NET 8)

Crestron 4-series driver for MiYue (米悦) background-music players, talking to the player's
**UPnP/SOAP** interface (MiyueLibrary / MiyueQueue / MiyueAudioSource / MiyueSystem /
MiyueSensor / MiyueGroup + standard AVTransport / RenderingControl). Its behaviour matches the
MiYue Control4 driver and the Home Assistant integration. The driver has three parts: a
pure-logic core (no Crestron dependency, covered by unit tests), a SIMPL# library (the Crestron
adapter), and two SIMPL+ modules (player control, and touch-panel list browsing).

> ⚠️ **Read section 10, "Known limitations", before using this on a production project.** This
> driver has never been run against a real 4-series processor and a real MiYue player, and the
> `.usp` files have never been compiled by SIMPL+. Budget time for troubleshooting on first
> import.

---

## Contents

1. [Compatibility](#1-compatibility)
2. [Required files](#2-required-files)
3. [Import and build steps](#3-import-and-build-steps)
4. [Setting the IP address](#4-setting-the-ip-address)
5. [Troubleshooting offline status](#5-troubleshooting-offline-status)
6. [Signals](#6-signals)
7. [Touch-panel list wiring example](#7-touch-panel-list-wiring-example)
8. [Scene invocation](#8-scene-invocation)
9. [TTS announcements](#9-tts-announcements)
10. [Multi-room sync groups](#10-multi-room-sync-groups)
11. [Chinese text display and encoding parameters](#11-chinese-text-display-and-encoding-parameters)
12. [Known limitations](#12-known-limitations)
13. [Related documents](#13-related-documents)

---

## 1. Compatibility

| Item | Requirement |
| --- | --- |
| Crestron processor | **4-series** (SIMPL# / SIMPL+ user-module architecture; non-4-series processors are not supported) |
| SIMPL Windows / SIMPL+ version | **(unconfirmed)** — no version was recorded as verified in this repository |
| Processor firmware version | **(unconfirmed)** |
| MiYue player model | **(unconfirmed)** — expected to align with the models supported by the Control4/HA integrations, but not individually verified against this driver |
| Build-machine environment | Windows with the **.NET 8 SDK** (or Visual Studio 2022) and `Crestron.SimplSharp.SDK.Library` 2.21.274, to produce the `.clz` |

### Verification status of each file (read this first)

This driver was developed without access to SIMPL Windows / SIMPL+. Before use on a real
project, an engineer with a SIMPL+ license **must** verify the following on Windows:

| File | Status | What is needed |
| --- | --- | --- |
| `MiYue.Crestron.clz` | Compiled against the real Crestron SDK 2.21.274, but **never run on a 4-series processor against a real player** | Run one player end-to-end in a test environment first — confirm HTTP transport, timers, SIMPL+ callbacks and UTF-16 strings all work — before rolling out to a production project |
| `MiYue Player v1.0.usp` and `MiYue Browser v1.0.usp` | **Never compiled by the SIMPL+ compiler** (hand-written text files) | Open in SIMPL+, run `Build > Save and Compile`, and fix whatever the compiler reports |
| `MiYue Player.umc` | Generated in the text format of a real SIMPL Windows 4.02 macro file, but **the object layout of the macro's argument definition (DefineArguments) is unknown and is currently left empty** | Fill in the argument definition by hand in SIMPL Windows, following "Rebuilding the macro" in section 12 — or skip the macro entirely and drag `MiYue Player v1.0` directly into the program |

---

## 2. Required files

| File | Purpose | Where it goes |
| --- | --- | --- |
| `MiYue.Crestron.clz` | SIMPL# library: all networking, SOAP parsing, polling and state-machine logic. Both `.usp` files load it via `#USER_SIMPLSHARP_LIBRARY "MiYue.Crestron"` | The SIMPL Windows program folder, or the global **User Modules** folder (alongside both `.usp` files, so the processor can resolve the reference) |
| `MiYue Player v1.0.usp` | Player control module: one instance per MiYue player (playback, volume, position, sources, scenes, sync groups, etc.) | SIMPL+ program library / user modules folder |
| `MiYue Browser v1.0.usp` | Touch-panel list-browsing module: paged lists for favorites / custom songlists / boards / radios / the current queue / scenes. Must be paired with a `MiYue Player v1.0` instance (same IP) | Same as above |
| `MiYue Player.umc` | A user macro that packages `MiYue Player v1.0` with its parameters, for easy reuse (**its argument definition is currently empty — see the table above**) | The SIMPL Windows **User Macro** folder |

The `.clz` is a build artifact, not shipped pre-built in the repository — see the build steps
below.

---

## 3. Import and build steps

1. **Build the SIMPL# library** (on Windows, with the .NET 8 SDK or Visual Studio 2022):

   ```
   dotnet build src/MiYue.Crestron/MiYue.Crestron.csproj -c Release
   ```

   This produces `src/MiYue.Crestron/bin/Release/net472/MiYue.Crestron.clz`. The `.clz` is
   self-contained (the core logic is compiled directly into the same assembly), so no extra
   netstandard runtime needs to be installed on the processor.

2. Copy `MiYue.Crestron.clz` and both `.usp` files into the SIMPL Windows program folder (or the
   User Modules folder).

   ![Searching for and adding the SIMPL# library / modules](README.assets/import-search-library.png)
   <!-- Screenshot needed: the SIMPL Windows screen for browsing to / adding MiYue.Crestron.clz
        and the two .usp files to the program library -->

3. Open each `.usp` file in **SIMPL+**, target **4-series**, and run
   `Build > Save and Compile`.

   > ⚠️ Both `.usp` files were written by hand and have never actually been compiled (see the
   > verification-status table in section 1). Fix every error and warning the compiler
   > reports — the unit tests only guarantee that the `#DEFINE_CONSTANT` numbers match the C#
   > side, that every method/delegate the module calls exists on the SIMPL# facade class, and
   > that the files are pure ASCII. None of that substitutes for an actual compile.

   ![SIMPL+ compile result](README.assets/simplplus-compile-result.png)
   <!-- Screenshot needed: the SIMPL+ output/error list window after compiling both .usp files -->

4. In SIMPL Windows, drag one `MiYue Player v1.0` into the program for each player. If you need
   touch-panel lists, also drag in `MiYue Browser v1.0` and set its `Player_IP_Address`
   parameter to the IP used by that **same** player's `MiYue Player v1.0` instance.

   ![Player module parameter properties](README.assets/player-parameters.png)
   <!-- Screenshot needed: the Parameters properties page of MiYue Player v1.0, showing
        IP_Address / Poll_Interval / Volume_Step / Debug_Mode / Unicode_Text -->

5. Program-wide string encoding: set `Unicode_Text=1` (UTF-16) so Chinese track titles/artist
   names display correctly. For an ASCII-encoded project, set the `Unicode_Text` parameter on
   both modules to `0` — the module then sends UTF-16LE byte strings, the same technique the
   legacy MiYue Control4 module uses. See section 11.

6. For diagnostics, set `Debug_Mode` to `1`: the module prints `[MiYue]`-prefixed lines to the
   processor console, and errors are also written to the processor's ErrorLog.

7. Run the unit tests to validate the core logic (any OS, no real device needed, no SIMPL+
   needed):

   ```
   dotnet test tests/MiYue.Core.Tests
   ```

---

## 4. Setting the IP address

Enter the player's LAN IP address in `MiYue Player v1.0`'s `IP_Address` parameter. The HTTP port
(49495–49520) is probed automatically — there is nothing to fill in for it.

> **Give the player a DHCP reservation or an ARP/IP binding. Do not set a static IP on the
> player itself.** The player firmware's UPnP service port drifts upward after every reboot (a
> known pupnp issue); the driver follows this automatically via the control URLs in
> `description.xml`. But if the player's IP address itself changes, the driver will not
> rediscover it on its own — you'll need a manual `Reconnect` or a processor program restart.

`MiYue Browser v1.0` does not connect to the player on its own — its `Player_IP_Address`
parameter must be set to the IP that some `MiYue Player v1.0` instance **in the same program**
is using; the browse module borrows that instance's existing connection.

Once the IP is set, watch `Online_Fb` go high. `Status_Fb` gives a bilingual (Chinese/English)
connection-status string (e.g. "已连接 / Online ..." or "未找到设备 / Not found at ... (retry
in N s)").

---

## 5. Troubleshooting offline status

`Status_Fb` / `Last_Error_Fb` are the first place to look; both are bilingual text. In order of
likelihood:

1. **VLAN segmentation** — when the processor and the player are on different subnets/VLANs,
   the `description.xml` probe requests may be blocked or delayed by routing policy. Put both on
   the same, unsegmented network first.
2. **AP isolation / client isolation** — if the MiYue player and the processor sit behind a
   wireless AP with client isolation on, they cannot see each other; isolation must be turned
   off.
3. **Network latency / packet loss** — the probe request timeout is **2 seconds** and the SOAP
   request timeout is **6 seconds** (with a further 10-second grace period before the watchdog
   calls a transfer "lost"). Poor network quality causes frequent disconnect/reconnect cycles.
4. **Port range 49495–49520** — the player's UPnP HTTP service listens starting at **49495** and
   drifts slowly upward on every reboot (up to 49520, caused by a pupnp file-descriptor leak).
   The driver probes this range in order, trying the last successful port first. **This port
   range must not be blocked by a firewall or ACL.**
5. **Offline detection and reconnect pacing** — the player is marked offline only after **3
   consecutive** transport failures (not a single timeout). Once offline, the driver retries the
   port probe with a **5 / 15 / 30 / 60 second** backoff; a successful hit brings it back online
   and remembers that port as the "last good port". **That port is kept in memory only** — a
   processor program restart or reload re-probes from 49495 (up to 26 ports, 2-second timeout
   each, so worst case roughly 52 seconds to reconnect).
6. Older firmware hides the MediaRenderer service (HTTP 404) when acting as a sync-group slave.
   Volume/mute reads then pause for about 10 poll cycles before retrying — **this is not treated
   as offline** and is expected behaviour.

> **When filing an issue, attach a complete network topology diagram** (processor, player,
> switches, APs — brands, models and how they connect), and note the exact text shown on
> `Status_Fb` / `Last_Error_Fb` at the time. Without this, remote diagnosis is very difficult.

---

## 6. Signals

### 6.1 Module parameters

| Module | Parameter | Meaning | Range | Default |
| --- | --- | --- | --- | --- |
| Player | `IP_Address` | player IP | string | — |
| Player | `Poll_Interval` | status poll period, in seconds | 1..60 | 3 |
| Player | `Volume_Step` | step size for `Vol_Up`/`Vol_Down` | 1..20 | 5 |
| Player / Browser | `Debug_Mode` | 1 = print diagnostics to the processor console (`[MiYue] ...`) | 0/1 | 0 |
| Player / Browser | `Unicode_Text` | 1 = send UTF-16 strings; 0 = send UTF-16LE byte strings (for ASCII-encoded projects) | 0/1 | 1 |
| Browser | `Player_IP_Address` | IP of the `MiYue Player v1.0` instance to browse (must exist in the same program) | string | — |
| Browser | `Page_Size` | rows per page; must match your panel list's row count | 1..20 | 10 |

### 6.2 Player module (MiYue Player v1.0)

Digital inputs act on the **rising edge** (a pulse) unless noted as a level.

| Group | Signal | Type | Direction | Meaning |
| --- | --- | --- | --- | --- |
| Connection / diagnostics | `Refresh` | D | in | re-send every output and re-read the device once |
| Connection / diagnostics | `Reconnect` | D | in | probe the port again immediately (skips the backoff timer) |
| Connection / diagnostics | `Online_Fb` | D | out | connected to the player |
| Connection / diagnostics | `Port_Fb` | A | out | HTTP port currently in use (49495..49520) |
| Connection / diagnostics | `Status_Fb` | S | out | connection-status text (bilingual), for panel display |
| Connection / diagnostics | `Last_Error_Fb` | S | out | description of the most recent command failure |
| Transport control | `Play` `Pause` `Play_Pause` `Stop` | D | in | AVTransport Play/Pause/Stop; `Play_Pause` toggles based on the current state |
| Transport control | `Next_Track` `Previous_Track` | D | in | AVTransport Next/Previous; ignored while radio, AUX, SPDIF or a DLNA cast is playing — see `Can_Skip_Fb` |
| Transport control | `Playing_Fb` `Paused_Fb` `Stopped_Fb` | D | out | current transport state (TRANSITIONING keeps the previous state) |
| Transport control | `Can_Skip_Fb` | D | out | whether next/previous can currently be used |
| Transport control | `Transport_State_Fb` | S | out | raw transport-state text (PLAYING / PAUSED_PLAYBACK / STOPPED / … / OFFLINE) |
| Volume | `Vol_Up` `Vol_Down` | D (level) | in | one step immediately, then another every 400 ms while held (step size = `Volume_Step`); ignored while the volume is unknown |
| Volume | `Volume_Set` | A | in | set volume, 0..100 |
| Volume | `Volume_Set_Raw` | A | in | set volume, 0..65535 (for panels with a raw slider) |
| Volume | `Mute_On` `Mute_Off` `Mute_Toggle` | D | in | mute control |
| Volume | `Volume_Fb` | A | out | current volume, 0..100 |
| Volume | `Volume_Raw_Fb` | A | out | current volume, 0..65535 |
| Volume | `Muted_Fb` | D | out | muted |
| Position | `Seek_Seconds` | A | in | seek within the current track, in seconds |
| Position | `Position_Fb` `Duration_Fb` | A | out | current position / total duration, in seconds; interpolated every second between polls while playing |
| Position | `Progress_Raw_Fb` | A | out | raw progress-bar value, 0..65535 |
| Position | `Position_Text_Fb` `Duration_Text_Fb` | S | out | position / duration text (m:ss) |
| Now playing | `Title_Fb` `Artist_Fb` `Album_Fb` | S | out | track metadata; artist uses `upnp:artist`, falling back to `dc:creator` (Android firmware) |
| Now playing | `Cover_URL_Fb` | S | out | cover-art URL, wireable directly to a panel dynamic graphic |
| Now playing | `Queue_Index_Fb` | A | out | current queue index, **1-based**; 0 = no queue index, or an external source |
| Now playing | `Queue_Total_Fb` | A | out | number of tracks in the current queue |
| Play mode | `Mode_Normal` `Mode_Repeat_All` `Mode_Repeat_One` `Mode_Shuffle` | D | in | set that play mode |
| Play mode | `Mode_Cycle` | D | in | cycle NORMAL → REPEAT_ALL → REPEAT_ONE → SHUFFLE → NORMAL |
| Play mode | `Mode_Normal_Fb` `Mode_Repeat_All_Fb` `Mode_Repeat_One_Fb` `Mode_Shuffle_Fb` | D | out | current play mode (mutually exclusive) |
| Play mode | `Play_Mode_Fb` | S | out | current play-mode text |
| Sources / external inputs | `Source_Music` `Source_SPDIF` `Source_Bluetooth` `Source_AUX` | D | in | switch source (`SelectSource`); switching to Music closes external inputs but does not resume the queue automatically |
| Sources / external inputs | `Input_SPDIF_On/Off` `Input_Bluetooth_On/Off` `Input_AUX_On/Off` | D | in | open/close that external input (`SetInputOpen`); **asynchronous on Android firmware** and may lag the feedback by tens of seconds — send once, don't repeat the press |
| Sources / external inputs | `Source_Music_Fb` `Source_SPDIF_Fb` `Source_Bluetooth_Fb` `Source_AUX_Fb` | D | out | currently active source |
| Sources / external inputs | `Has_SPDIF_Fb` `Has_Bluetooth_Fb` `Has_AUX_Fb` | D | out | whether that hardware input exists (varies by model) |
| Sources / external inputs | `Source_Fb` | S | out | current source text |
| Sources / external inputs | `Bluetooth_Status_Fb` | A | out | raw Bluetooth status value (`GetExternalInputs.BluetoothStatus`) |
| Casting | `Play_URL` | S | in | cast a stream URL; if this player is a sync-group slave, it is automatically redirected to the group leader |
| Scenes | `Scene[1..16]` | D | in | run the n-th enabled scene on the device (name on `Scene_Name[n]`); scenes are **activate-only** — the driver provides no scene-editing feature |
| Scenes | `Scene_Execute` | S | in | run a scene by id, name or trigger code |
| Scenes | `Scene_Count_Fb` | A | out | number of scenes currently enabled on the device |
| Scenes | `Scene_Name[1..16]` | S | out | the name in that slot (empty if unused) |
| TTS | `TTS_Text` | S | in | speak this text (`PlayTTS` requests always carry an explicit volume of 1..100, so older firmware never gets stuck permanently muted after an empty/0 volume) |
| TTS | `TTS_Volume` | A | in | announcement volume, 1..100; 0 = use the current playback volume (or 30 if that is also 0) |
| TTS | `TTS_To_Group` | D (level) | in | while high, an announcement is also sent to **every** member of this player's sync group |
| Sync group | `Group_Become_Master` | D | in | make this player a sync-group master |
| Sync group | `Group_Leave` | D | in | leave the current group; if fewer than 2 members would remain, the whole group is dissolved |
| Sync group | `Group_Dissolve` | D | in | send LeaveGroup to every member of the group |
| Sync group | `Group_Join_Master` | S | in | IP of another player **in this program**: this player joins that player's group as a slave |
| Sync group | `Group_Add_Slave` | S | in | IP of another player **in this program**: add it to this player's group |
| Sync group | `Group_Master_Fb` `Group_Slave_Fb` | D | out | current role in the group (from `GetGroupInfo`) |
| Sync group | `Grouped_Fb` | D | out | in a group of 2 or more members, or this player is a slave |
| Sync group | `Group_Busy_Fb` | D | out | a group operation is in progress (don't re-issue group commands while this is high) |
| Sync group | `Group_Member_Count_Fb` | A | out | number of members in the group |
| Sync group | `Group_Role_Fb` `Group_Master_IP_Fb` `Group_ID_Fb` | S | out | role / master IP / group ID text |
| Sync group | `Group_Members_Fb` | S | out | member names, leader first, comma-separated (only players visible in this program are counted) |
| Device info | `Device_Name_Fb` `Model_Fb` `Firmware_Fb` `UDN_Fb` | S | out | device name / model / firmware version / UPnP UDN |

### 6.3 Browser module (MiYue Browser v1.0)

| Group | Signal | Type | Direction | Meaning |
| --- | --- | --- | --- | --- |
| Opening a list | `List_Liked` `List_Songlists` `List_Boards` `List_Radios` `List_Queue` `List_Scenes` | D | in | open "favorites / custom songlists / boards / radios / current queue / scenes" respectively, at page 1 |
| Opening a list | `List_Title_Fb` | S | out | title of the current list |
| Opening a list | `Player_Found_Fb` | D | out | the `MiYue Player v1.0` instance named by `Player_IP_Address` exists in this program |
| Navigation | `Back` | D | in | go back from a songlist's/board's track list to the list |
| Navigation | `Can_Back_Fb` | D | out | whether "back" currently applies |
| Navigation | `Refresh` | D | in | reload the current page |
| Navigation | `Busy_Fb` | D | out | a fetch is in progress (for a loading indicator) |
| Paging | `Page_Next` `Page_Prev` `Page_First` | D | in | next page / previous page / first page |
| Paging | `Goto_Page` | A | in | jump to page n (1-based) |
| Paging | `Has_Prev_Page_Fb` `Has_Next_Page_Fb` | D | out | whether a previous/next page exists |
| Paging | `Page_Fb` `Page_Count_Fb` | A | out | current page number (1-based) / total pages |
| Paging | `Items_On_Page_Fb` | A | out | rows on the current page — wire to the list's "Set Number of Items" |
| Paging | `Total_Items_Fb` | A | out | total item count in the current list |
| Play / select | `Item_Select[1..20]` | D | in | press row n of the current page: track lists → `ReplaceQueue` with the whole list and play from that track; songlists/boards → open its tracks; the current queue → `SeekToTrack`; scenes → `ExecuteSensor` |
| Play / select | `Item_Clicked` | A | in | equivalent to `Item_Select[n]`, for Smart Graphics lists' "Item Clicked" feedback |
| Play / select | `Play_All` | D | in | play the whole list from track 1 (for the current-queue list: restart at track 1) |
| Play / select | `Item_Is_Current[1..20]` | D | out | current-queue list only: whether row n of this page is playing now |
| Row content | `Item_Text[1..20]` | S | out | row's main title (track / songlist / radio / scene name) |
| Row content | `Item_Sub[1..20]` | S | out | row's subtitle (artist, or track count for a songlist/board) |
| Row content | `Item_Icon[1..20]` | S | out | row's cover-art URL, wireable directly to a panel dynamic graphic |
| Status | `Status_Fb` | S | out | status text (bilingual) |

---

## 7. Touch-panel list wiring example

Use a Smart Graphics **Subpage Reference List** with as many rows as `Page_Size` (10 by
default). Give each row one button, two text fields and one dynamic graphic:

```
buttons List_Liked / List_Songlists / List_Queue ...   → Browser digital inputs of the same name
list "Set Number of Items"          (analog) ← Items_On_Page_Fb
row n button press                   (digital) → Item_Select[n]   or   list "Item Clicked" → Item_Clicked
row n text 1                          (serial)  ← Item_Text[n]
row n text 2                          (serial)  ← Item_Sub[n]
row n graphic URL                     (serial)  ← Item_Icon[n]
row n highlight                       (digital) ← Item_Is_Current[n]
prev/next page buttons → Page_Prev / Page_Next, visibility ← Has_Prev_Page_Fb / Has_Next_Page_Fb
back button → Back, visibility ← Can_Back_Fb; title ← List_Title_Fb; page ← Page_Fb / Page_Count_Fb
```

Now-playing page: `Title_Fb` / `Artist_Fb` go to text fields, `Cover_URL_Fb` goes to a
dynamic-graphic URL, `Progress_Raw_Fb` drives a progress bar, `Volume_Raw_Fb` feeds a volume
slider's display (with the slider's own output wired back to `Volume_Set_Raw`), and
`Can_Skip_Fb` gates the next/previous buttons.

![Touch-panel list properties](README.assets/panel-list-properties.png)
<!-- Screenshot needed: the Smart Graphics Subpage Reference List's properties panel, showing
     Number of Items and the per-row Serial/Digital join configuration -->

![Panel running — now playing page](README.assets/panel-now-playing.png)
<!-- Screenshot needed: the running panel's now-playing page (title/artist/cover/progress/volume) -->

![Panel running — list browsing page](README.assets/panel-browse-list.png)
<!-- Screenshot needed: the running panel's songlist/favorites browsing page, with paging buttons -->

---

## 8. Scene invocation

Scenes can only be **activated** — this driver does not support creating or editing scenes,
matching the Home Assistant integration (HA also dropped scene editing). The scene itself still
needs to be created and enabled beforehand in the MiYue app or on the player.

- `MiYue Player v1.0` provides 16 direct buttons, `Scene[1..16]`: pressing one runs the
  **n-th enabled** scene on the device. The corresponding name is on `Scene_Name[n]`, so a panel
  button's label can be driven dynamically.
- The number of enabled scenes on the device is reflected on `Scene_Count_Fb`. For more than 16
  scenes, use `Scene_Execute` (serial input — a scene id, name or the device's trigger code) or
  `MiYue Browser v1.0`'s `List_Scenes` list (paged; `Item_Select[n]` runs that scene).
- Scenes are polled every 30 seconds (or refreshed immediately on a topology change); name/count
  changes automatically flow through to `Scene_Name[n]` / `Scene_Count_Fb` — no manual
  `Refresh` needed.

![Scene buttons and Scene_Name feedback](README.assets/scene-buttons.png)
<!-- Screenshot needed: panel scene buttons with dynamic labels (button text wired to Scene_Name_Fb) -->

---

## 9. TTS announcements

- Writing the text to speak into `TTS_Text` (serial input) triggers the announcement
  immediately — no separate "execute" signal is needed.
- `TTS_Volume` (analog input, 1..100) sets the announcement volume; 0 means "use the current
  playback volume" — or **30** if that is also 0. The `PlayTTS` request the driver sends
  **always carries an explicit volume of 1..100**, deliberately — some older firmware, given an
  empty or 0 volume, mutes permanently and never recovers on its own.
- During an announcement, the device briefly reports its transport state as PLAYING. The driver
  ignores the **2 poll cycles** immediately following a TTS request, so a panel doesn't briefly
  show "playing" or misread the normal pause/stop state.
- `TTS_To_Group` (digital input, a **level**, not a pulse) — while high, subsequent `TTS_Text`
  announcements are sent to **every member** of this player's sync group (the device has no
  "broadcast within group" action; each member gets its own `PlayTTS` call). Keep this signal
  low for a normal single-player announcement.

---

## 10. Multi-room sync groups

Group semantics match the Home Assistant integration (HA's `group.py`), and groups can only be
arranged **between players in the same SIMPL program**:

- `Group_Join_Master` (serial input — the IP of another `MiYue Player v1.0` instance) makes this
  player join that IP's group as a slave; `Group_Add_Slave` (serial input — an IP) instead pulls
  that player into this player's group. The IP **must be one that some `MiYue Player v1.0`
  instance in this program is using**, or the driver has nothing to orchestrate — the member
  list only counts players visible in this program. Groups configured from the MiYue app are
  still visible via each player's own `GetGroupInfo` polling, but a member not present in this
  program will not show up in `Group_Members_Fb`.
- Internal sequencing: read the master's authoritative `GetGroupInfo` (GroupID / MulticastAddr /
  MasterIp) first, send `SetGroupConfig(..., Role=Master)` to the **master itself** first, then
  send the same GroupID / MulticastAddr / the master's own IP with `Role=Slave` to each slave in
  turn; after sending, wait about **900 ms** (the device applies group changes asynchronously),
  then re-read `GetGroupInfo` to confirm — a successful SOAP call does not by itself mean the
  group has taken effect. `Group_Busy_Fb` stays high while a group operation runs; every group
  command is queued and none are dropped, so there's no need to wait for `Group_Busy_Fb` to go
  low before the next step — but avoid firing several group commands at the same devices at
  once.
- `Group_Leave` leaves the current group; if fewer than 2 members would remain afterward,
  `LeaveGroup` is sent to **all** remaining members and the group is fully dissolved (never left
  as a "group of one"). `Group_Dissolve` sends `LeaveGroup` to every member directly.
- Command semantics match HA: ordinary commands (play/pause/volume, etc.) always go to the
  device that was actually pressed; only `Play_URL` is automatically redirected to the group
  leader when this player is a slave. Android firmware's `SeekToTrack` pulls a slave out of its
  sync group, so **a slave's next/previous** is allowed only when Linux firmware reports
  `CurrentIndex = -105` (the sync-slave sentinel) — otherwise `Can_Skip_Fb` stays low.
- Older firmware may hide the MediaRenderer service (HTTP 404) on a slave; that device's
  volume/mute readings then pause for about 10 poll cycles before retrying. This is expected and
  is not treated as offline.

---

## 11. Chinese text display and encoding parameters

- Each module has a `Unicode_Text` parameter: when the whole program handles strings as
  **UTF-16** (the SIMPL Windows project property `Unicode_Text=1`), set both modules'
  `Unicode_Text` parameters to **1**, and track titles, artist names, scene names and other
  Chinese text display correctly.
- For an **ASCII**-encoded project (`Unicode_Text=0`), set the module parameters to **0** as
  well — the modules then send **UTF-16LE byte strings**, the same technique the legacy MiYue
  Control4 module uses; the panel needs to decode/display them the same way. **The two
  `Unicode_Text` settings must match**, or Chinese text will come out garbled or blank.
- `Cover_URL_Fb` / `Item_Icon[1..20]` are already ready-to-use image URL strings — wire them
  straight to a panel's dynamic-graphic URL property; no further decoding is needed.
- Local-library metadata (NAS/USB) on some firmware carries leftover GBK encoding. The core
  library repairs this automatically, so panels and users normally need to do nothing; if a
  particular track title still displays incorrectly, report it along with the text shown on
  `Status_Fb` / `Last_Error_Fb` at the time.

---

## 12. Known limitations

- **Sync groups can only be arranged between players in the same SIMPL program.** The IP given
  to `Group_Join_Master` / `Group_Add_Slave` must correspond to a `MiYue Player v1.0` instance
  in this program.
- **Ordinary commands on a slave go to the slave itself** — only `Play_URL` is redirected to the
  group leader. Android's `SeekToTrack` pulls a slave out of its group, so a slave's
  next/previous is allowed only when Linux firmware reports `-105`.
- **The last successfully connected port is kept in memory only** — a processor program restart
  or reload re-probes starting at 49495 (up to 26 attempts, 2-second timeout each).
- **SOAP requests are never automatically resent.** The player is marked offline, and a new port
  probe triggered, only after 3 consecutive transport failures.
- **Not implemented:** collect/uncollect favorites, browsing the local library (artist/album/
  folder) and NAS/DMS, alarms, scene editing, and voice-file playback over the legacy TCP
  protocol. None of these are provided by the Home Assistant integration either, and per this
  repository's own rule of following HA's behaviour, they are excluded here as well.
- **At most 2 SOAP requests in flight per player at any time**; polls never overlap. There is a
  60-second poll-cycle watchdog and a 16-second per-request watchdog (6-second request timeout
  plus a 10-second grace period).
- **The following three items have not been verified in a real environment** (see section 1):
  `MiYue.Crestron.clz` has never run on real 4-series hardware; neither `.usp` file has ever
  been compiled by SIMPL+; `MiYue Player.umc`'s macro argument definition is empty.

### Rebuilding the macro (if the `.umc` won't open, or has no argument definition)

1. In SIMPL Windows, choose `File → New User Macro`.
2. Put `MiYue Player v1.0` into Logic.
3. In the Argument Definition, add every input and output signal plus the 5 parameters
   (`IP_Address`, `Poll_Interval`, `Volume_Step`, `Debug_Mode`, `Unicode_Text`), in the order
   given in the table in section 6.2, wiring each to the module pin of the same name; set each
   module parameter to the matching macro parameter (`#IP_Address`, and so on).
4. Save it as `MiYue Player.umc`.

After changing the `.usp` file, running `python macro/gen_umc.py` regenerates the skeleton of
this text file (the argument-definition part still needs to be filled in by hand in SIMPL
Windows).

![Macro icon and pins](README.assets/macro-icon.png)
<!-- Screenshot needed: MiYue Player.umc's icon in the SIMPL Windows program tree once rebuilt,
     and its expanded list of input/output pins -->

---

## 13. Related documents

- [Firmware flashing guide](../../firmware/flashing-guide.md) — MiYue player firmware upgrade steps
- For protocol-level details (SOAP arguments, contract differences), contact MiYue technical
  support for internal reference material

---

## Summary of "unconfirmed" items listed in this deliverable

The following have no basis in this repository (code, `.usp`, `.umc`, `README.md`, `CLAUDE.md`,
`tests/`) and are marked "(unconfirmed)" throughout the guide. Technical support should fill
these in before publishing:

1. The specific MiYue player models this driver has been verified to support (expected to align
   with the Control4/HA model list, but not individually verified against this driver).
2. The minimum firmware version required on the player.
3. The minimum SIMPL Windows / SIMPL+ version required.
4. The minimum firmware version required on the Crestron 4-series processor.
