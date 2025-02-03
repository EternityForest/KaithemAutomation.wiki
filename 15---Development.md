# Dev Info



## Installation 

```bash
git clone --depth 1 https://github.com/EternityForest/KaithemAutomation
cd KaithemAutomation
```

Now you have the repo cloned, all the relevant commands are in the Makefile.
This is an interpreted package, and we use Poetry and pipx,
but we also use Make just to keep commands in one handy place.


### Install system packages 🔠

Many of these have to do with audio features, not all are needed. See Makefile for what is actually
installed. This also installs virtualenv support.

It installs the full suite of GStreamer plugins, and OpenCV
for NVR object detection, so it's a bit heavy.

```bash
make root-install-system-dependencies
```

### Get pipx and Poetry 🌻

Skip this if you already have them!

```bash
# pipx is a wonderful tool that installs
# Applications in virtual environments
# and makes them available on the command line.

sudo apt install pipx

python3 -m pipx ensurepath

# Poetry manages project
# specific virtual environments
pipx install poetry
```

After doing this, log out and log back into the py.
The program doesn't appear in your usable packages until you do that, because Debian strangely enough doesn't have the directory
on PATH by default

### Install kaithem in the project folder virtualenv 🍱

Now that you have the system dependencies, you should have pipx from your package manager.

cd into the folder you cloned, probably with
`cd ~/KaithemAutomation`

```bash
# This line tells Poetry to put
# it's virtualenv right in the project folder
# Where apps like VS Code will know how to work with it
# If you intend to do any development.

# If you already have a .venv in your folder, it
# May be best to delete it and start over.
poetry config --local virtualenvs.in-project true

# This config setting is needed on many platforms,
# the keyring is not used with Kaithem and on
# some systems enabling it crashes everything.
poetry config --local keyring.enabled false

poetry install -v

# Poetry will run it in the virtualenv
poetry run python dev_run.py

# Hit Ctrl-C to stop. may need to try a few times if there are mamy active threads, or just wait a few.

# On some systems, to use audio mixing
# You may need to run 'sudo make root-use-pipewire-jack'
# And prefix everything that uses JACK with pw-jack

# pw-jack poetry run python dev_run.py


```

Expect this to take a few minutes.  If it gets stuck at Preparing...
it is probably not actually stuck and just needs a few.  It should only be 15mins max though, at least on a Pi4.

Then visit http://YOUR_PI_ADDRESS:8002/index and log in with your normal Linux username and password.

Most likely it will be http://raspberrypi.local:8002/index  if you
kept the defaults when installing.

## Poetry debugging

Poetry should not require root.  If it thinks it does, it's a bug and you probably need
`export PYTHON_KEYRING_BACKEND=keyring.backends.null.Keyring`


## Testing

VS Code's Pytest explorer should work. Or just press the debug button on test_run.py.

In addition we also test the web UI with Playwright, which you install with npm.

Run testing_server.py, which creates a clean environment in /dev/shm and runs a fresh server, that has an admin:test-admin-password user set up.

From there you can run the tests in the playwright directory.

Starting soon, having mosquitto installed will be required to run the tests, and it will spin up a temporary mqtt server.


## Building for release

The [freeze-wheel](https://github.com/cloud-custodian/poetry-plugin-freeze) plugin is used to pin dependencies in the final release version.

Handsdown is used to generate the API docs.

Use `make dev-build`  to build everything.


## Code Style

Everything should be formatted with Ruff.

## Naming conventions 

Everything except JavaScript stuff should be snake_case unless it needs to be compatible with an existing standard.

Starting in 0.80.0, config keys, tag points, and resources will be auto-converted to snake_case.

We use scullery's snake_compat module to automatically convert to camelCase for the JS side, matching the common JS convention.

## Pre-commit

Kaithem has a basic [pre-commit](https://pre-commit.com/) file. For now it only does fairly trivial stuff like syntax checks,
there are no plans to add anything that would be slow.

## VSCode Dev

dev_run.py can be your entry point for debug. If you get weird errors, check your debug launch config and
make sure it's not overriding the interpreter, because then you would be running outside the virtualenv.

## Architecture Notes

* Lots of stuff still uses the old Mako templates. New stuff should use Jinja2
* Ideally don't make any new custom pages at all.  Use the Dialogs generator API for simple stuff.
* We are moving to be more plugin based.
* Serving file resources to users is handled by the Pages plugin
* Top level global stuff is undesirable because it's outside of the module import/export. Everything should be stored in a module unless it's a raw python plugin.

## Debugging

It shouldn't happen, but if things get real messed up, use SIGUSR1 to dump the state of all threads to /dev/shm/
"killall -s USR1 kaithem" works if you have setproctitle.

### with GDB

If using GDB python, you may need to use "handle SIG32 nostop" to suppress annoying notifications:

gdb python3
$handle SIG32 nostop
$run YOUR_KAITHEM_PY_FILE

## Tests
The new unit tests initiative uses pytest.  Use the test_run.py file if you want to run them in the debugger.

## Goals, Priorities, Architecture 


### Automated Tests
Right now I think that the biggest weak point of Kaithem is the lack of unit tests.  Ideally any function touched should get a test.

As this is a smaller project, I think higher level integration tests make more sense a lot of the time than low level strict per-function tests, especially as there is not a lot of nontrivial algorithms work here, most stuff just sets up state and calls libraries.

### Chandler

Random notes:

* The Chandler Web UI uses camelCase while the python side uses (mostly..) snake_case, the APIs convert.

The code for Chandler is pretty horrifying in places. Specifically anywhere that the web meets the python side.

The first priority in fixing this is that all these little inconsistently named setter functions the web uses to set properties of cues and scenes must go.

They are being replaced with a setSceneProperty function, and anything that needs setter code on scenes and cues is getting replaced with @properties.

As scenes are not exposed to users in a documented API currently, this can be done slowly over time, due to the amount of manual testing needed.

## The Widget System

The widgets were originally primarily real widgets like sliders and text boxes.  Now most things use the api_widget which just provides an abstract web socket link using the machinery original developed for widgets.

The browser side(after v0.77) can reconnect automatically if disconnected. To ensure that this works, assign your widget an id manually, so that it preserves it's identity across server reboots.

This is especially important for features like the Chandler slideshow view, where the browser might not be accessible for manual reloading.

## Style Guide

* Don't Reinvent Wheels
* Focus on not breaking stuff, but move old code towards modern best practices.
* Keep compatibility. Take every opportunity to use existing formats and allow interoperability with existing tools
* Files over Databases.  Assume anything a user manually edits is likely something they want to version control.
* Pay very strong attention to unnecessary disk wear. Every single time you write to disk is a potential SD card corruption incident on cheap Pi cards.
* Any code that deals with external hardware must auto-reconnect.  Remember this is meant to run for years unattended.
* This is not webscale. This runs on Raspberry Pis on a LAN.
* It doesn't need to handle a million requests a minute. If the function is slow,  try to give it a cache and move on.
* This is not a minimalist project, but random utilities that don't really benefit at all from integration, really shouldn't be integrated.


## Why are alarms configured in tag points separate from device

Alarms are considered partly local, install specific config, whereas device config may be included in a module shared across sites.



## Poetry in VS Code


This post has some advice.  
https://stackoverflow.com/questions/59882884/vscode-doesnt-show-poetry-virtualenvs-in-select-interpreter-option

```
You just need to type in your shell:

poetry config virtualenvs.in-project true
The virtualenv will be created inside the project path and vscode will recognize.

If you already have created your project, you need to re-create the virtualenv to make it appear in the correct place:

poetry env list  # shows the name of the current environment
poetry env remove <current environment>
poetry install  # will create a new environment using your updated configuration
```


## The PDF User Manual

The PDF for this manual is built using [md-manual-template](https://github.com/LibreSolar/md-manual-template)

It is A5 by default as I think A4/Letter is a large unwieldy size that is less relevant for many modern uses.