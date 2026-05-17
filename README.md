---
**Author:** Jimmy Källhagen  
**Project:** [Nordix](https://github.com/jimmykallhagen/Nordix)  
**Nordix Desktop Environment** Yggdrasil
**License:** SPDX-License-Identifier: GPL-3.0-or-later
---

# _**#======================================================#**_
#    Installer for the frozen Hyprland stack "Pree LUA"
# _**#======================================================#_**

---
## nx-hyprinstall
**handles the entire hypr*-frozen stack:**
  - Downloading packages from aur
  - Installing dependencies and updating
  - Compiling and installing the entire hypr*-frozen stack in the correct order
  - Handles overwriting any old hyprland files that for some reason always remain and create conflicts even after deleting the packages

---

 **the Hyprland stack order:**

   *  1 hyprland-protocols-frozen
   *  2 hyprutils-frozen
   *  3 hyprlang-frozen
   *  4 hyprwayland-scanner-frozen
   *  5 xdg-desktop-portal-hyprland-frozen
   *  6 aquamarine-frozen
   *  7 hyprgraphics-frozen
   *  8 hyprwire-frozen
   *  9 hyprtoolkit-frozen
   * 10 hyprcursor-frozen
   * 11 hyprland-qt-support-frozen
   * 12 hyprpolkitagent-frozen
   * 13 hypridle-frozen
   * 14 hyprlock-frozen
   * 15 hyprland-guiutils-frozen
   * 16 hyprland-frozen
   * 17 hyprpicker-frozen

---

## Usage

```Fish
nx-hyprinstall

########################################################
 #                 Nordix - Ygddrasil                 #
 # Installer for the frozen Hyprland stack Pree LUA #
########################################################

#======================================================#
# Install the Hyprland stack in correct order:

   *  1 hyprland-protocols-frozen
   *  2 hyprutils-frozen
   *  3 hyprlang-frozen
   *  4 hyprwayland-scanner-frozen
   *  5 xdg-desktop-portal-hyprland-frozen
   *  6 aquamarine-frozen
   *  7 hyprgraphics-frozen
   *  8 hyprwire-frozen
   *  9 hyprtoolkit-frozen
   * 10 hyprcursor-frozen
   * 11 hyprland-qt-support-frozen
   * 12 hyprpolkitagent-frozen
   * 13 hypridle-frozen
   * 14 hyprlock-frozen
   * 15 hyprland-guiutils-frozen
   * 16 hyprland-frozen
   * 17 hyprpicker-frozen

# For usage type:

     nx-hyprinstall -h or --help

#======================================================#
```

```Fish
nx-hyprinstall -h
usage: nx-hyprinstall [options]

options:
    -h/--help          :help
    -d                 :Install dependencies
    -c                 :Clone the hypr*-frozen git repos
    -i                 :Install the cloned repo's - Compile
    -a                 :All - Automatic install
```

---
