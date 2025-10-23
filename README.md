# Versal Manifest
`versal-manifest` is a repo to fetch all necessary dependencies required to build
and develop with various software stacks pertaining to the AMD Versal.

`versal-manifest` repo was designed to use the git-repo tool (commonly
just named `repo`). `repo` is a tool built on top of Git. `repo` helps
manage many Git repositories, does the uploads to revision control systems,
and automates parts of the development workflow. `repo` is not meant to
replace Git, only to make it easier to work with Git when dealing with several
nested git repos. The `repo` tool is an executable Python script that you can
put anywhere in your path.

## Installation
Because `repo` is a single script, it can be easily installed manually
with the following commands:

```bash
curl https://storage.googleapis.com/git-repo-downloads/repo > repo
chmod a+rx ./repo
mv ./repo /usr/bin # Or move it somewhere refrencable by your PATH
```

Many distros include repo, so you might be able to install from there (as
shown below), however, they are often outdated and the above manual
method is preferred.

Debian/Ubuntu:
```bash
sudo apt-get install repo
```

### [OPTIONAL] Using keychain to manage SSH Keys
Due to the large amount of repositories that the repo tool can pull down,
it can be annoying to type in your SSH passphrase every time you want to
push to the Git server. You can have keychain, an SSH agent, manage your
keys for you so you only need to enter in your SSH passphrase once for
all subsequent repos when pushing/pulling.

```bash
sudo apt-get install keychain
```

Then add the following line to your `~/.bashrc` file:

```bash
eval $(keychain --eval <private_ssh_key>)
```

Where `<private_ssh_key>` is the name of your private_ssh_key file. For
example, `id_ed25519` or `id_rsa` are two common private ssh key file names.

## Fetching Required Dependencies

As more efforts at JPL focus on utilizing Versal, more XML manifest files can be added to this repo. 
This will help unify Versal efforts around the lab, as well as facilitate software reuse from other 
repos.

NOTE: Some of the manifest files use SSH protocol for fetching repos so make sure you have your SSH 
public key registered on your GitHub/GitLab account (whichever one this code is hosted on).

The below commands gather dependencies required to build all software for their respective
designs. This includes all source code for building the Linux OS and applications running 
on the ARM Cortex-A72, as well as any software for the other compute elements in the Versal 
(AI/DSP Engine, FPGA, etc.) required for running the design. 

Select which design pertains to what you are trying to build below:

### versal-lvs-img-cross-corr-design

```bash
mkdir lvs-versal-workspace
cd lvs-versal-workspace
repo init -u ssh://git@github.jpl.nasa.gov/atowens/versal-manifest.git -b scarthgap -m lvs-img-cross-corr-design.xml
repo sync -j4
```

### versal-sar-backprojection-design

```bash
mkdir sar-backproject-versal-workspace
cd sar-backproject-versal-workspace
repo init -u ssh://git@github.jpl.nasa.gov/atowens/versal-manifest.git -b scarthgap -m sar-backprojection-design.xml
repo sync -j4
cd versal-sar-backprojection-design
git lfs install
git lfs pull
```

NOTE: This design uses Git LFS. Refer to 
[versal-sar-backprojection-design:git-lfs-installation](https://github.jpl.nasa.gov/atowens/versal-sar-backprojection-design/?tab=readme-ov-file#git-lfs-installation) 
for more info.

For more information on how to **build** and **flash** the Versal SAR Backprojection design, follow the 
[versal-sar-backprojection-design](https://github.jpl.nasa.gov/atowens/versal-sar-backprojection-design) repo instructions.
