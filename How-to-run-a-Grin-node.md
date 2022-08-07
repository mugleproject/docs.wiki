This page is intended to provide basic instructions on how to get started running a Mugle node.

# Prerequisites

* Linux (x86-64 only) or MacOS
* Relatively recent hardware
* Some Linux command line knowledge very helpful
* rust 1.31+ (use [rustup]((https://www.rustup.rs/))- i.e. `curl https://sh.rustup.rs -sSf | sh; source $HOME/.cargo/env`)
  * if rust is already installed, you can simply update version with `rustup update`


## Downloading the Software

The latest Mugle release can be found on the project [Release Page](https://github.com/mugleproject/mugle/releases). Binaries are currently provided for Linux and OSX.

Distribution-specific releases will likely appear over time, and will be listed here.

# Installation

## Linux (all distributions)
Download the zipped binary to your machine, and unzip it using the terminal. This will unzip a single file called `mugle`, which contains both the server and wallet software. 

For now, we'd recommend placing this somewhere relative to your home directory, and editing your path environment variable to ensure the `mugle` executable is available from wherever you run it. All of this can be done by running the following commands in the directory to which you downloaded mugle.

```
mkdir -p ~/mugle
tar xzf mugle-v1.0.0-479973573-linux-amd64.tgz -C ~/mugle
echo export 'PATH=~/mugle:$PATH' >> ~/.bashrc
source ~/.bashrc
```

# Running a Mugle Node

After following the installation steps, simply run Mugle:

```
mugle
```

Or, to run a Floonet (i.e. test network) node:

```
mugle --floonet
```

And that is it! The Mugle TUI (Text-User-Interface) should appear and your node should automatically sync up with the blockchain.

# Configuring your Mugle node

By default, your Mugle node keeps all of its configuration files and data in the `~/.mugle` directory under your user home. The main server configuration file can be found in the file `~/.mugle/main/mugle-server.toml` (`~/.mugle/floo/mugle-server.toml` for Floonet). This file is fully documented, and contains many configuration options for your Mugle server. Leaving these values at their defaults should work for most people who simply want to run a node.

## Running from a Custom Directory

You can also keep Mugle's data and configuration files in a custom directory. From the directory in which you want Mugle to store its files, run:

```
mugle server config
```

This will create a `mugle-server.toml` file in the current directory that is configured to place its data files in the same directory. The `mugle` command will always check the current directory for a `mugle-server.toml` file, and if one is found it will use it instead of `~/.mugle/main/mugle-server.toml`.

# Further Help

You can view further details on the various commmand-line options available from mugle using the help command:
```
mugle help
mugle client help
mugle server help
```
