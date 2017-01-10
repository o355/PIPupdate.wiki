PIPupdate, starting with version 1.1, will now let you type in arguments into the command line, launching different parts of PIPupdate.

None of these features are available, and are here (not) to tease you about the future of PIPupdate. If you always want to contribute, drop a PR!

*psst...PR in GitHub lang means Pull Request, I was confused initially myself*

# Requirements.txt install (PIPupdate 1.1 and later)

Launched with the argument `-r` or `--requirements`. Selecting this option will let you perform an easy requirements.txt install.

This part of PIPupdate will let you input the program name that you want to install (CaSe SeNsItIvE), along with the specific version you want to install. When you first select the argument, you will input how many programs you want to install. You can always install more programs if you said the amount of programs you wanted to install was lower than the amount you actually wanted to install.

As of now, there is no way to exempt these programs from getting updated with PIPupdate, although I'll probably add that option later down the road (#1.4.1)

# Force-reinstall everything (PIPupdate 1.2 and later)

Launched with the argument `-fr` or `--forcereinstall`. Selecting this option will force reinstall all packages, including PIP.

Simple. A chimp could figure out what this does. I have a pet chimp (psst...I don't. I have a dog, however!), and he actually typed all of this himself!

# Uninstall everything (PIPupdate 1.3 and later)

Launched with the argument `-u` or `--uninstallall`. Selecting this option will, quite simply, uninstall all packages, except for PIP, setuptools, and wheel.

A confirmation to the user is also presented, making sure that they actually want to uninstall everything.

# Options (PIPupdate 1.4 and later)

Launched with the argument `-o` or `--options`. Selecting this option will launch a settings menu, in which users can exempt packages from getting updated, and a few other options that are yet to come.

# Verbose logging (PIPupdate 1.4.1/1.5 and later)

Launched with the argument `-vb` or `--verboselog`. Selecting this will enable verbose logging. Instead of seeing this:

`PIPupdate: Now attempting to update package notverboselogging`

You'll see this!

`[00:30:00] PIPupdate 1.4.1 INFO | no args | Updating package verboselogging via #commandgoeshere`

In the initial 1.4.1 release, verbose logging will ONLY be added to the updater, and will eventually propagate to the rest of PIPupdate by 1.5.

# Force-update all programs (PIPupdate 2.0)

Launched with the argument `-f` (it couldn't be -fu...you know why.) or `--forceupdate`. Since in 2.0, PIPupdate will finally get around to updating packages THAT ONLY NEED TO BE UPDATED, this option will of course, forcefully update all packages.