This is a simplified version of the tutorial from the [How to: Run a Mugle node on Google Cloud for free](https://github.com/mugleproject/docs/wiki/How-to%3A-Run-a-Mugle-node-on-Google-Cloud-for-free) page.

### Create a Google Account
- Visit http://cloud.google.com and set up an account as an individual. 
- This will require a debit or credit card, they do a $1 reserve charge on your card to ensure it's valid. 
- As part of signing up you also get [$300 in free trial credits](https://cloud.google.com/free-trial/) to spend within 12 months.

### Create a VM
- Using the GUI, go to [Compute Engine](https://console.cloud.google.com/compute) / [VM Instances](https://console.cloud.google.com/compute/instances). In the menu on that page you should see a "[New VM Instance](https://console.cloud.google.com/compute/instancesAdd)" button. Click that. If the GUI menus or links change, just figure out how to spin up a new VM instance. 
- Configure the VM to your preferences. I chose Debian GNU/Linux 9 (stretch) amd64 with 8vCPUs, 30gb memory, and 100gb storage. This is overkill just to run a node, but I'm impatient and this downloads and syncs in ~10min. The [f1-micro in the Always Free tier](https://cloud.google.com/free/docs/gcp-free-tier#always-free-usage-limits) with 5gb of storage will work too, but it takes ~60min to setup. 
- When the VM is read you'll see a green check mark next to the name of the VM. Click on the SSH drop-down menu, then ctrl click to open an SSH shell in a new browser tab.

### Download and Update Stuff
```
sudo apt-get install build-essential
sudo apt install git nano tmux zlib1g-dev libncursesw5-dev libssl-dev clang cmake libncurses5-dev libncursesw5-dev zlib1g-dev pkg-config
sudo apt-get update
sudo apt-get upgrade

curl https://sh.rustup.rs -sSf | sh; source $HOME/.cargo/env
# choose option 1)
rustup update

git clone https://github.com/mugleproject/mugle.git
cd mugle
cargo build --release

sudo apt-get update
sudo apt-get upgrade

PATH=$PATH:$HOME/mugle/target/release:/home/YOUR_USERNAME/.cargo/bin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games

$ mugle
# should open up the command line app and start syncing 
```

Good luck! :)