# Slacker Flatpak

`slacker-flatpak` is a GTK4/libadwaita window for the **Flatpak** applications
on a Slackware system: browse what your remotes offer, install, open, update
and remove applications, for your user or system-wide, and set up gaming
without multilib from one place.

> A program of its own, next to [[Slacker GUI]]. It is built from
> `slacker-flatpak-VERSION-source.tar.gz`, which carries slacker and
> slacker-gui too; the three source tarballs make the same `slacker` package,
> so install one of them (see [[Installation]]). It changes nothing in slacker
> or in your Slackware packages.

Like slacker-gui it holds **no Flatpak logic of its own**. Everything on screen
comes from running the `flatpak` command and reading what it prints, or from
the data flatpak itself keeps on disk; every change is made by `flatpak`. Each
page shows the exact commands it ran, so you can run the same ones in a
terminal. If the window and the terminal ever disagree, the terminal is right.

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#161b22','primaryBorderColor':'#1f6feb','primaryTextColor':'#e6edf3','lineColor':'#6e7781','fontFamily':'monospace'}}}%%
flowchart LR
  F["slacker-flatpak<br/>(your user)"]:::blue -->|"read-only:<br/>flatpak list, remotes, pin..."| K["flatpak"]:::green
  F -->|"changes:<br/>flatpak install, update, uninstall..."| K
  K -->|"your user's Flatpak"| U["~/.local/share/flatpak"]:::green
  K -->|"system-wide Flatpak"| H["flatpak's system helper<br/>(polkit decides)"]:::grey
  H --> S["/var/lib/flatpak"]:::green
  K --> W["live output and<br/>flatpak's own questions<br/>in a window"]:::blue
  classDef grey fill:#0d1117,stroke:#6e7781,color:#8b949e;
  classDef blue fill:#0d1117,stroke:#1f6feb,color:#e6edf3;
  classDef green fill:#0d1117,stroke:#2ea043,color:#e6edf3;
```

---

## Starting it

Start **Slacker Flatpak** from the desktop menu, or run `slacker-flatpak`, as
your **normal user**. It refuses to start as root: as root, "your user" would be
root's own Flatpak, and the whole window would run privileged.

It never uses pkexec or sudo. Changes to your user's Flatpak need no
privileges at all. Changes to the system-wide Flatpak go through flatpak's own
**system helper**, and polkit decides: with flatpak's usual rules, a member of
`wheel` installs, updates and removes without a password, while changing a
system-wide remote asks for one.

It needs:

- `flatpak` itself. It is not part of Slackware; `slacker search flatpak` shows
  which of your repositories offer it. Without it the window says so and does
  nothing else.
- the system helper (`flatpak-system-helper`) for system-wide changes. The
  window shows whether it is there.
- a polkit authentication agent in the session (every full desktop has one).

---

## The window

![slacker-flatpak](flatpak-window.png)

Four views, switched at the top of the window (at the bottom in a narrow
window). Remotes and Overview and Checks are in the main menu (☰).

| View | Shows | Reads | Changes it can make |
|---|---|---|---|
| **Explore** | every application your remotes offer, as tiles with their icons, by category | the appstream data flatpak keeps on disk | Install |
| **Installed** | installed applications, per installation; runtimes behind a switch | `flatpak list`, `flatpak pin` | Open, Reinstall, Uninstall, Remove Unused |
| **Updates** | updates waiting, per installation | `flatpak remote-ls --updates` | Update |
| **Gaming** | the next step, gaming remotes, launchers, graphics extensions, a few system checks | `flatpak remotes`, `flatpak list`, the appstream data and metadata files, `/sys` and `/proc` | Add, enable or remove a remote, Install, Open |
| **Remotes** (menu) | every remote of both installations, disabled ones too | `flatpak remotes --show-disabled` | enable or disable a remote |
| **Overview and Checks** (menu) | flatpak version, system helper, installations, counts, warnings | the commands above | - (Check changes nothing) |

### Explore

- **Categories** at the side, each with how many applications it has; in a
  narrow window they become a drop-down next to the search bar.
- **Search** as you type: it looks at the name, the description and the ID, in
  the chosen category.
- Nothing is downloaded for this view. It reads the appstream data and icons
  flatpak already keeps for each remote, refreshed by every `flatpak update`. A
  remote without such data is named under the search bar ("Not shown").
- An application offered by two remotes has a tile for each.

### An application's page

A tile, or a row on Installed, opens the application's page:

- icon, name, description, ID, branch and the remote it comes from, and a
  **Website** link when its appstream data has one (http and https only);
- one row per installation it is in, with **Open**, **Reinstall** and
  **Uninstall**; or
  **Install** when it is not installed;
- **From a terminal**: the same actions as commands, to copy;
- what flatpak says about it: `flatpak info` and its permissions when it is
  installed, or what it asks for (`flatpak remote-info --show-metadata`) when
  it is not.

**Install** asks which installation (your user's Flatpak is the default),
says whether the remote is set up there, and shows the permissions the
application asks for before anything starts.

**Open** runs `flatpak run --user|--system --branch=BRANCH ID`, from the
installation you chose, with your normal environment. It runs on its own; its
output is not kept. A message says it is starting; a window can take a while
to show, and the **first start of Steam** downloads Steam's own update (some
400 MB) before any window appears. If the application is already running
(started from here or anywhere else, as `flatpak ps` lists it), Open does not
start it again at once: it says so, with `flatpak ps` to see what runs and
`flatpak kill ID` to stop it. **Show it** runs `flatpak run` once more; a
Steam closed to the tray (its icon in the panel) then shows its window.

**Reinstall** runs `flatpak install --reinstall --user|--system REMOTE ID//BRANCH`
in the change window, with flatpak's own question. It is offered only when the
remote it came from is set up and enabled in the same installation, and is
not the remote of a `.flatpak` file. The data in `~/.var/app` is kept. flatpak
removes the old copy first: if the install then fails, the application stays
removed, and **Install** brings it back.

### Installed

- Your user's applications and the system-wide ones in separate groups, each
  with its size and **Open**. "also in ..." marks an application installed in
  both.
- **Show runtimes** lists the runtimes and extensions too. Runtimes that flatpak
  keeps on purpose are tagged **pinned** (see below). **Remove Unused...** runs
  `flatpak uninstall --unused` for that installation.

### Updates

The check asks each enabled remote, one at a time, over the network. It runs
by itself when the window opens, after each change (remotes added, switched
or removed included) and after **Refresh**, and **Check for Updates** runs it
again; nothing is updated without **Update...**. A remote that cannot be
reached hides only its own updates: the installation says "Could not ask:
NAME" (tagged **not checked**), "No updates found" then reads "from the
remotes that answered", and flatpak's message is under **Messages from
flatpak**. **Update...** runs `flatpak update` for one installation. The
Updates view shows how many updates the last check found.

### Gaming

One place to set up gaming on Slackware. The launchers on Flathub bring their
32-bit libraries as Flatpak runtime extensions, not from Slackware, so they
need no multilib. Everything on this view goes to **your user's Flatpak**; the
system-wide one is shown, never changed.

**Next step**, at the top, names the one thing still needed to play, in this
order, with its button where there is one: add Flathub (or enable it), install
a launcher, install the NVIDIA extension that matches the running driver, and
its 32-bit one once a Steam or Wine launcher is installed. When nothing needed
is missing it says **Ready to play**. Each row below is tagged **needed** or
**optional**, so the extras are easy to leave alone.

1. **Remotes**: Flathub, Flathub Beta and GeForce NOW (NVIDIA), each with a
   link to its own page.
   - **Add...** shows the two commands first and asks, then runs
     `flatpak remote-add --user --if-not-exists NAME https://....flatpakrepo`
     and `flatpak update --appstream --user NAME`. The second one downloads
     the remote's catalog, so its applications show here and in Explore;
     `remote-add` alone does not.
   - If flatpak added the remote **without GPG verification** (it does that,
     without a word, when the `.flatpakrepo` file carries no key), the window
     stops there, downloads nothing more and shows
     `flatpak remote-delete --user NAME`. It does not remove the remote itself.
   - A disabled remote has **Enable** instead. A remote set up only
     system-wide is tagged so, and can still be added for your user.
   - A remote set up for your user has **Remove...**:
     `flatpak remote-delete --user NAME`, after a question, in the change
     window. If something is still installed from it, flatpak lists it and
     asks whether to remove that too; answering No keeps everything (the
     remote stays). `--force` is never used.
2. **Launchers and tools**: Steam (Flathub's package, not Valve's own),
   Heroic, Lutris, Bottles, RetroArch, Prism Launcher, Sober and GeForce NOW
   (from NVIDIA's remote; its runtime comes from Flathub, so add Flathub too);
   and the tools ProtonPlus, ProtonUp-Qt, Protontricks and Flatseal.
   - Each says when to pick it ("Start here if you have a Steam library").
     The tools are add-ons, tagged optional. **Protontricks** runs Winetricks
     in a Steam game's Proton prefix. **Flatseal** changes the permissions of
     Flatpak applications, for example to give Steam or Protontricks a game
     library on another disk (slacker-flatpak itself never changes
     permissions).
   - **Install...** opens the same install window as Explore; **Open** when it
     is already installed. A row opens the application's page: always when it
     is installed (even if its remote has no catalog), otherwise when the
     catalog has it.
   - Without its remote, a row says which remote it needs.
3. **Graphics**:
   - With the NVIDIA driver loaded, its version is read from
     `/sys/module/nvidia/version`, and the matching
     `org.freedesktop.Platform.GL.nvidia-X-Y-Z` and `GL32` extensions (branch
     `1.4`) are checked; **Install...** if they are missing. flatpak normally
     installs the matching one by itself on the next update, so after a driver
     upgrade run Updates. AMD and Intel use Mesa, which comes with the runtime.
   - The **MangoHud**, **gamescope** and **vkBasalt** Vulkan layers
     (optional). A layer works only in the launchers whose runtime takes its
     branch, so each row says whom it is for, for example "MangoHud, for Steam
     (Platform 26.08)": install the one for the launcher you play with. The
     view reads the branches from the launchers' metadata files (the
     application's, then its runtime's
     `[Extension org.freedesktop.Platform.VulkanLayer]` group). If a file
     cannot be read, every `org.freedesktop.Platform` branch in your user's
     Flatpak is offered for that launcher. The tools and GeForce NOW (its
     games run on NVIDIA's servers) get no layers. Before a launcher is
     installed, the view says so instead. An installed layer is removed from
     **Installed** with **Show runtimes**.
4. **Your system**, read only. Commands that would change it are shown, not
   run:
   - `/dev/uinput`: whether you can write to it (Steam Input makes its virtual
     controllers there). If not, a link to Valve's
     [steam-devices](https://github.com/ValveSoftware/steam-devices) udev
     rules; if it is missing, `modprobe uinput` as root.
   - **Valve's controller rules** (steam-devices): whether they are installed.
     Without them, PlayStation and Switch controllers get gyro and touchpad
     only for a user in the `input` group; see
     [Game controllers](#game-controllers).
   - `vm.max_map_count`: below 1048576 some games crash; the view shows the
     `sysctl` command and where to keep the setting (`/etc/sysctl.d/`).
   - `/dev/ntsync` (optional): whether the kernel's NT synchronization for
     Wine and Proton is there. On Slackware it is a module that is not loaded
     by itself; see [NT synchronization](#nt-synchronization-ntsync).

The commands behind the buttons are listed at the bottom of the view, as on
the other views.

---

## Making changes

No command the window runs carries `-y`, `--assumeyes`, `--noninteractive` or
`--delete-data`. A change opens a window with flatpak's **live output**, and
flatpak asks its own questions there, as on a terminal ("Proceed with these
changes to the user installation? [Y/n]"); the window shows each one with
**Yes** and **No**. When the same runtime is in two of your remotes, flatpak
asks which one to use ("Which do you want to install (0 to abort)? [0-2]");
the window shows a button for each remote it lists and **None**, which
answers 0 and stops there. Stop before any Yes answers 0 too.

- You always see flatpak's own list of what it will install, update or remove
  before anything happens, end-of-life runtimes it removes by itself included.
- When an update gives an application **new permissions**, they are shown above
  the output, not left in it.
- Answering **No** ends with "Cancelled": nothing was changed by that step.
- **Stop** is always there (and the window's close button leads to it).
  Before you have said Yes, it answers "n" if flatpak is asking, or ends flatpak
  if it is still looking; nothing has changed yet.
  After a Yes it asks once more, then stops flatpak (SIGTERM, then SIGKILL three
  seconds later). For the system-wide Flatpak the system helper itself is not
  stopped (that would need root); the window says so and suggests
  `flatpak repair`.
- Uninstall keeps the application's data in `~/.var/app`.
- When polkit refuses a system-wide change, the window says what the usual
  reasons are.

When a change ends, every view is read again.

---

## Remotes

- Every remote of both installations is listed, the **disabled** ones too
  (plain `flatpak remotes` leaves those out).
- The switch of a remote runs `flatpak remote-modify --enable` or `--disable`.
  Disabling asks first; a disabled remote stays set up, with its key, but
  nothing is installed, updated or found from it. For a system-wide remote
  polkit asks for a password.
- A remote made by installing a `.flatpak` file (`NAME-origin`, no URL) has no
  switch: nothing can come from it. That application is updated by installing a
  newer file.
- **Other remotes you can add** lists Flathub Beta and Fedora Flatpaks as
  commands to copy, with a link to each project's page. The window does not run
  them here. The only remotes it adds or removes itself are the three on the
  [Gaming](#gaming) view, for your user.

---

## Overview and Checks

- flatpak's version and path, the system helper, the installations and how much
  is in each.
- **Worth a look**: export folders missing from `XDG_DATA_DIRS` (applications
  may not show in the desktop menus), an application installed twice, an
  enabled remote without GPG verification. A banner at the top of the window
  says when there is something here, or when flatpak printed messages.
- **Check the installations**: `flatpak repair --user|--system --dry-run`, which
  verifies every installed file against its checksum and **changes nothing**.
  If damaged files are found, the window says so.

---

## What it does not do

These stay in the terminal, on purpose:

- **repairing** an installation (`flatpak repair` without `--dry-run`). It
  deletes what is damaged first and then downloads it again; an application
  installed from a `.flatpak` file cannot be downloaded again and is left
  removed.
- adding or removing any remote other than the three on the Gaming view, and
  changing a remote's other settings
- changing anything on the Slackware system (sysctl, udev rules, kernel
  modules): the Gaming view only shows those commands
- running as root, or anything through pkexec or sudo
- changing an application's permissions (`flatpak override`)
- downloading anything for display (screenshots, remote icons)

---

## Good to know

- **Text size**: **Ctrl** with **+** / **-**, or Ctrl and the mouse wheel,
  makes the text of slacker-flatpak's windows larger or smaller, in steps of
  10% (70% to 250%); **Ctrl+0** goes back to the desktop's own size. The size
  is kept in `~/.config/slacker-flatpak/zoom` (one number). The tiles in
  Explore and their icons grow and shrink with it.
- **Pinned runtimes**: flatpak pins a runtime that was installed by name, and
  `flatpak uninstall --unused` never removes a pinned one. Hover the **pinned**
  tag for the command that unpins it.
- **Two installations**: your user's Flatpak (`~/.local/share/flatpak`) and the
  system-wide one (`/var/lib/flatpak`) are separate. The window always says
  which one it means, never just "system", so it is not mistaken for the
  Slackware system.
- **XDG_DATA_DIRS**: see [Applications not in the menu](#applications-not-in-the-menu).
- The commands each view ran are listed at its bottom, as typed. flatpak runs
  with `FLATPAK_FANCY_OUTPUT=0` and `LC_ALL=C.UTF-8`, so its tables are plain
  and its messages untranslated.

---

## Applications not in the menu

After installing a Flatpak application you may expect it in your desktop's
menu, to click on. On Slackware it often is not there, and **Overview and
Checks** says "Not on XDG_DATA_DIRS".

**Why.** The menu finds applications through the `XDG_DATA_DIRS` variable.
flatpak's `/etc/profile.d/flatpak.sh` adds its two folders to it
(`~/.local/share/flatpak/exports/share` and `/var/lib/flatpak/exports/share`),
but only a login shell reads that file, and a desktop session started by a
display manager or by `startx` may not be one. Distributions with systemd get
the folders another way; Slackware has no systemd, so every user of a
Slackware flatpak package can meet this, whoever packaged it.

**Check.** In a terminal opened from the desktop:

```
echo "$XDG_DATA_DIRS"
```

Empty, or without the two flatpak folders: the menu does not see Flatpak
applications.

**The applications still run** without any of the fixes below: **Open** in
slacker-flatpak, or `flatpak run ID` in a terminal. slacker-flatpak changes
nothing here itself: it is a setting of your session, not of Flatpak.

Pick one fix, then log out and in again:

1. **Only your user, only Plasma, nothing in `/etc`.** Plasma reads the `*.sh`
   files in its `env` folder when it starts. As your user:

   ```
   mkdir -p ~/.config/plasma-workspace/env
   printf '. /etc/profile.d/flatpak.sh\n' > ~/.config/plasma-workspace/env/flatpak.sh
   ```

2. **Every user, every desktop. This changes a system setting.** If
   `pam_env` is in your PAM setup (`grep pam_env /etc/pam.d/system-auth`
   shows a line, and that line has no `conffile=`), one line in
   `/etc/security/pam_env.conf` sets the variable at every login. As root:

   ```
   echo 'XDG_DATA_DIRS DEFAULT=@{HOME}/.local/share/flatpak/exports/share:/var/lib/flatpak/exports/share:/usr/local/share:/usr/share' >> /etc/security/pam_env.conf
   ```

   `@{HOME}` becomes each user's own home, and `DEFAULT=` applies only when
   the variable has no value already. It is a change to PAM's configuration
   and applies to every login of every user, not only to Flatpak; undo it by
   removing that line.

3. **Other desktops and window managers**: make the script that starts your
   session read `/etc/profile.d/flatpak.sh` (for `startx`, your `.xinitrc`).

After the fix, `echo "$XDG_DATA_DIRS"` shows the two flatpak folders first,
and the warning is gone the next time slacker-flatpak starts.

---

## Windows games (Proton)

A game whose Steam page shows only the Windows icon still plays on Linux
through **Proton**, the compatibility tool built into Steam. The Steam
Flatpak downloads Proton by itself, and the 32-bit parts it needs come with
Steam (see [Gaming](#gaming)); nothing more to install.

- Recent Steam turns Proton on for every game. In an older Steam, the
  switch "Enable Steam Play for all other titles" (Settings, Compatibility)
  has to be on, or such a game has no Install button.
- One game, one Proton version: the game's Properties, Compatibility.
- Before buying or installing, look the game up on
  [ProtonDB](https://www.protondb.com): players report how it runs on Linux
  and with which settings.
- Some online games with anti-cheat do not run, because their publisher has
  not allowed it on Linux. That cannot be fixed on your side.
- A game that does not start with Valve's Proton may start with Proton-GE:
  install ProtonPlus or ProtonUp-Qt from the Gaming view, add Proton-GE with
  it, and pick it in the game's Compatibility.
- Wine and Proton run some games better with the kernel's NT
  synchronization: see [NT synchronization](#nt-synchronization-ntsync).

Steam's menus change from version to version; when this page and Steam
disagree, Steam is right.

### The Steam Flatpak is not Valve's

Flathub's own page for it says so: it is a community package, not
officially supported by Valve, and bugs go to its issue tracker on Flathub,
not to Valve. Two things follow from it being a Flatpak:

- A game library on another disk (or anywhere outside your home) needs
  access first, as Flathub's page says:

  ```
  flatpak override --user --filesystem=/path/to/your/Steam/Library com.valvesoftware.Steam
  ```

  or the same with Flatseal (Gaming view, tools). `flatpak info
  --show-permissions com.valvesoftware.Steam` shows what it can reach now.
- Valve's own package is the native one, and it needs 32-bit libraries on
  the system (multilib), which Slackware64 does not ship.

---

## Game controllers

On Slackware, elogind gives the logged-in user access to `/dev/uinput` and to
gamepads seen as joysticks (`/dev/input/event*`), through its `uaccess`
rules. So, with nothing more:

- **Xbox controllers** (the `xpad` driver) work in Steam and in games.
- **PlayStation and Switch controllers**: elogind gives the logged-in user
  only their joystick device. Their touchpad and motion-sensor devices are
  `root:input`, so only users in the `input` group can read them
  (`adduser` suggests `input` among the additional groups for desktop users,
  but does not add it by default; run `id` to see your groups), and their
  raw HID device (`/dev/hidraw*`), which Steam Input uses for gyro,
  touchpad, lights and its own button mapping, stays root's:
  `crw------- root root`. Tested with a DualShock 4 over USB: for a user in
  the `input` group, buttons, touchpad and gyro worked in Steam even
  without the rules below; with the rules, Steam opened the controller's
  `hidraw` device itself. Rumble worked through the kernel driver, but
  Steam's own Rumble and Identify Controller tests did nothing; the cause
  was not found.

Valve's **steam-devices** rules give the logged-in user that access (and to
Valve's own hardware and VR headsets). They use `uaccess`, which works with
Slackware's elogind. The Gaming view says whether they are installed; it
looks for a rules file named `*steam-input*`, or one naming Valve's USB id
`28de`, in `/etc/udev/rules.d`, `/lib/udev/rules.d` and
`/usr/lib/udev/rules.d`.

**Do you need them?** Run `id`. If `input` is among your groups, you may
not: the DualShock 4 above worked in Steam without them (other controllers
were not tested). If `input` is not there, install them for gyro, touchpad
and Steam Input.

**Install them.** This changes the system, not Flatpak; slacker-flatpak only
shows the steps. As root:

1. Get `60-steam-input.rules` from
   [steam-devices](https://github.com/ValveSoftware/steam-devices) (and
   `60-steam-vr.rules` too if you have a VR headset).
2. Put it in `/etc/udev/rules.d/`.
3. Load it:

   ```
   udevadm control --reload-rules
   udevadm trigger
   ```

4. Unplug the controller and plug it in again (or turn it off and on for
   Bluetooth).

**Check**, with the controller connected:

```
ls -l /dev/hidraw*
getfacl /dev/hidraw*
```

The controller's `hidraw` should now list your user (`user:NAME:rw-`).
Remove the file from `/etc/udev/rules.d/` to undo it.

---

## NT synchronization (ntsync)

Wine and Proton can use the kernel's NT synchronization, through the device
`/dev/ntsync`, to run Windows games closer to the way Windows does. The Steam
Flatpak uses it as it is: no permission or override is needed.

Slackware's kernel has it, as a module (`CONFIG_NTSYNC=m`), but the module is
**not loaded by itself**, so `/dev/ntsync` is missing and the Gaming view
says "/dev/ntsync is missing". Games still run without it.

**Check:**

```
ls -l /dev/ntsync
```

**Load it until the next reboot.** As root:

```
modprobe ntsync
```

**Load it at every boot.** Slackware's `rc.modules` reads
`/etc/modules-load.d/`. As root:

```
echo ntsync > /etc/modules-load.d/ntsync.conf
```

Both change the system, not Flatpak; slacker-flatpak only shows the commands.
Undo the second by removing that file. Once loaded, the device is
`crw-rw-rw-`, so your user and the Steam Flatpak can open it:

```
flatpak run --command=sh com.valvesoftware.Steam -c 'ls -l /dev/ntsync'
```

If it is there but your user cannot open it (an older kernel), the Gaming
view says so; a udev rule on the system would then have to give access.

---

## See also

- [[Slacker GUI]] - the window for your Slackware packages.
- [[Security]] - verification and trust in slacker; slacker-flatpak does not
  touch slacker or its packages.
