# Gamepad Remapping Tool

Remap the buttons that Canoe and Kachikachi (the console's SNES and NES emulators) see, from the console itself. Map the front ports, or give each USB controller model its own mapping.

It is an add-on for [my Options Menu fork](https://github.com/DefKorns/OptionsMenu/releases) and does not work with any other UI.

![Front ports](https://raw.githubusercontent.com/wiki/DefKorns/om-gamepad-remapping-tool/images/04_front_ports.png)

## Pages

- [Using the remapper](Using-the-remapper): open it, remap one button or all of them, save and restore
- [Supported controllers](Supported-controllers): the ready-made profiles, front-port controllers, and what doesn't work
- [Adding a controller](Adding-a-controller): make a new USB controller work, ship a profile for it, and give its buttons names
- [Files and mapping format](Files-and-mapping-format): where the mappings live on the console, their permissions, and the file format

## Install

**From my Mod Hub (recommended):** in hakchi open **Manage repositories**, add `https://defkorns.github.io/hakchi-repo/`, then install **Options Menu** and **Options Menu - Gamepad Remapping Tool**.

**By hand:** download `om-gamepad-remapping-tool.hmod` from [Releases](https://github.com/DefKorns/om-gamepad-remapping-tool/releases), put it in hakchi's `user_mods` folder, then install it from hakchi (**Modules → Install extra modules**).

On a console with RetroArch 1.8.4 Xtreme SC, use the Options Menu **compat** build as the base: the USB service loads the private libstdc++ it installs.

## Links

- [Source and releases](https://github.com/DefKorns/om-gamepad-remapping-tool)
- [Options Menu wiki](https://github.com/DefKorns/OptionsMenu/wiki)
