# Configuration

Cagebreak supports configuration through three separate channels:

  1. Command line arguments
  2. Environment variables
  3. Configuration file

## Command line arguments

Command line arguments modify the specific runtime behaviour of
the compositor, such as screen rotation, decorations, etc.
The available command line options are documented
[here](https://github.com/project-repo/cagebreak/blob/master/man/cagebreak.1.md).

In addition to the above-mentioned arguments, a further option `-D`
is available when `cagebreak` is built in debug mode. This argument
enables the damage-debug mode, in which all regions of the screen
which are not rerendered are colored red in order to facilate
debugging of damage-tracking issues.

## Environment variables

The environment variables recognized by `cagebreak` configure the
way the keyboard behaves. A summary of the recognized environment
variables is given [here](https://github.com/project-repo/cagebreak/blob/master/man/cagebreak.1.md).

## Configuration file

Cagebreak reads configuration on start-up from the
`$XDG_CONFIG_PATH/cagebreak/config` config file (defaults
to `~/.config/cagebreak/config`). Here, keybindings, start-up
applications, workspace layout and more can be configured.
A description of the syntax used in this file is given [here](https://github.com/project-repo/cagebreak/blob/master/man/cagebreak-config.5.md).

Please note that this file is required to be present in order for
`cagebreak` to run. An example configuration file can
be found [here](https://github.com/project-repo/cagebreak/blob/master/examples/config).

A description of the syntax employed within the configuration
is given [here](https://github.com/project-repo/cagebreak/blob/master/man/cagebreak-config.5.md)
