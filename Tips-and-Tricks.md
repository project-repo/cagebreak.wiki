The following are tips and tricks on using cagebreak and/or wayland
that we found useful and therefore decided to collect here. Some of
these may not work as expected on your system, however we have done
our best to try and make these as generic as possible. Nevertheless,
if this is the case, please open an issue or inform us of what went
wrong, so we may improve this page.

# Remapping capslock

While this was relatively easy to achieve using xorg, the lack of
a centralized method for remapping keys on wayland has made remapping
keys much more difficult. After trying many different approaches,
we concluded that the easiest way to achieve this is actually remapping
the keys on a system-wide scale. For instructions on how to
achieve this, see [the Arch Linux wiki page](https://wiki.archlinux.org/index.php/Linux_console/Keyboard_configuration)
(should work for other distributions too).

# Getting firefox to run under wayland

In order to activate wayland support for firefox the following
two environment variables must be set:

  * `MOZ_USE_WAYLAND=1`
  * `GDK_BACKEND=wayland`

# Cagebreak -s output

The output of `cagebreak -s` is relative to the environment in which it is called.

When invoked inside of a different cagebreak session, `cagebreak -s` will display inputs and outputs as they appear to this (nested) cagebreak instance.

Invoke `cagebrake -s` from the TTY if you want to display native hardware devices.
