# NMRFAM-Sparky

NMRFAM-Sparky is a graphical program for the analysis of multidimensional NMR spectra, maintained by the National Magnetic Resonance Facility at Madison (NMRFAM), University of Wisconsin-Madison.

Each release is a single archive for 64-bit Linux, with its own bundled Python 2.7, so no separate Python installation is needed.

## Download

- [NMRFAM-Sparky 1.470 (Sparky 3.196), latest release](https://github.com/UW-NMRFAM/NMRFAM-SPARKY-releases/releases/latest)
- [NMRFAM-Sparky 1.470 (Sparky 3.190), for older Linux systems](https://github.com/UW-NMRFAM/NMRFAM-SPARKY-releases/releases/tag/v3.190)
- [All releases](https://github.com/UW-NMRFAM/NMRFAM-SPARKY-releases/releases)

On Windows, you can install NMRFAM-Sparky in the Windows Subsystem for Linux (see [Windows (WSL)](#windows-wsl) below). On macOS, we recommend using NMRFAM-Sparky through [NMRbox](https://nmrbox.org).

### Which version do I need?

| Your system | Download |
|---|---|
| Ubuntu 20.04 or newer, Debian 11 or newer, RHEL or Rocky Linux 9 or newer | Sparky 3.196: `nmrfam-sparky-3.196-linux64.tar.gz` |
| Older systems, such as Ubuntu 18.04 or RHEL/Rocky Linux 8 | Sparky 3.190: `nmrfam-sparky-linux64.tar.gz` |

Sparky 3.196 does not run on the older systems. It installs without an error, but `sparky` then stops with a message ending in `GLIBC_2.29' not found`. If you see that message, install Sparky 3.190 instead.

To check your system, run `cat /etc/os-release`.

## Requirements

- 64-bit Linux (see the table above)
- `sudo` permissions

### Windows (WSL)

NMRFAM-Sparky runs in the [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/install), with Ubuntu as the Linux system. Its windows open on your Windows desktop through WSLg, the part of WSL that displays Linux programs. WSLg needs Windows 11 or Windows 10 build 19044 or later, and WSL 2, which is the default for new installations. See Microsoft's [Run Linux GUI apps with WSL](https://learn.microsoft.com/windows/wsl/tutorials/gui-apps) for details.

1. If you don't have WSL yet, open PowerShell as administrator, run `wsl --install`, and restart Windows. This installs Ubuntu. If you already have WSL, run `wsl --update` instead, so that it includes WSLg.
2. Open Ubuntu from the Start menu and follow the [installation](#installation) steps below inside it. A new Ubuntu installation is current, so use Sparky 3.196.
3. Files you download with your Windows web browser are in `/mnt/c/Users/<your Windows user name>/Downloads` inside Ubuntu.

## Installation

The steps are the same for both versions. Only the file name in step 2 changes.

1. Download the archive for your system from the [releases page](https://github.com/UW-NMRFAM/NMRFAM-SPARKY-releases/releases).

2. Open a terminal, go to the folder you downloaded it to, and extract it. For Sparky 3.196:

   ```bash
   tar -xzf nmrfam-sparky-3.196-linux64.tar.gz
   ```

   For Sparky 3.190:

   ```bash
   tar -xzf nmrfam-sparky-linux64.tar.gz
   ```

3. Go to the extracted folder:

   ```bash
   cd nmrfam-sparky-linux64
   ```

4. **RHEL and Rocky Linux only:** install these libraries first. The installer's own library step does not work on current Red Hat systems.

   ```bash
   sudo dnf install tcsh gtk2 libXft libSM libICE dejavu-sans-fonts
   ```

5. Run the installer with the bundled Python, giving the destination directory. For example, to install in `/usr/local/sparky`:

   ```bash
   sudo python2.7/bin/python2.7 ./install.py /usr/local/sparky/
   ```

   When it asks `Dependent library installation: Is this your first installation (Y/n) ?`, answer **Y**.

   **Ubuntu 22.04:** if the installer then shows `The following packages will be REMOVED: usrmerge` and asks `Do you want to continue? [Y/n]`, answer **n**. `usrmerge` is part of the operating system. The library it was trying to add is only needed for Ponderosa Client (see [Ponderosa Client](#ponderosa-client) below).

6. After the installation is complete, you should be able to run the program with the command:

   ```bash
   sparky
   ```

### Messages you can ignore during installation

The installer tries to install some libraries that current Linux releases no longer provide, so it prints errors that do not affect Sparky:

- lines starting `E:` (Ubuntu) or `Error: Unable to find a match` (RHEL and Rocky Linux)
- `ln: failed to create symbolic link '/usr/local/sparky/lib/libz.so': File exists`
- `libz.so.1 not found...`
- Sparky 3.190 only: `Sorry: TypeError: compile() expected string without null bytes` and two `SyntaxError` messages

### If the `sparky` command is not found

Add the `bin` directory of your installation to your `PATH`. Using the example destination above:

- **tcsh/csh**: add this line to `~/.cshrc`:

  ```tcsh
  setenv PATH /usr/local/sparky/bin:${PATH}
  ```

- **bash**: add this line to `~/.bashrc`:

  ```bash
  export PATH=/usr/local/sparky/bin:$PATH
  ```

Then open a new terminal (or log out and back in).

### Upgrading

Remove the old installation, then install the new version as above:

```bash
sudo rm -rf /usr/local/sparky
```

Your own projects and settings are in your home folder, so removing the installation does not touch them.

## After installation

### Example data

Sparky comes with an example project (two NOESY spectra of the TAT peptide). The installed copy is read-only, so copy it to your home folder before you work with it:

```bash
cp -r /usr/local/sparky/example ~/sparky-example
```

Then, in Sparky, open `~/sparky-example/Projects/example.proj` from the **File** menu.

### The manual

The **Help** menu cannot open the manual on current Linux desktops. Open it in your web browser instead:

```
file:///usr/local/sparky/manual/index.html
```

### Ponderosa Client

Open Ponderosa Client from Sparky's **NMRFAM** menu, not from the terminal.

It needs an older PNG library, `libpng12`. On Ubuntu 20.04 and on RHEL/Rocky Linux 8, the installer adds it. On Ubuntu 18.04, 22.04 and 24.04, add it with these commands:

```bash
wget -O /tmp/libpng12.deb http://mirrors.kernel.org/ubuntu/pool/main/libp/libpng/libpng12-0_1.2.54-1ubuntu1_amd64.deb
dpkg-deb -x /tmp/libpng12.deb /tmp/libpng12
sudo cp -a /tmp/libpng12/lib/x86_64-linux-gnu/libpng12.so.0* /usr/local/lib/
sudo ldconfig
```

Ponderosa Client is not available on RHEL or Rocky Linux 9, which no longer provide `libpng12`. The rest of Sparky works normally there.

## More help

- [Installation guide](https://kb.wisc.edu/nmrfam/142417) in the NMRFAM Knowledge Base
- [Getting started with NMRFAM-Sparky](https://kb.wisc.edu/nmrfam/165328), a tutorial
- Questions: [nmrfam-head@biochem.wisc.edu](mailto:nmrfam-head@biochem.wisc.edu)

## How to cite

If you use NMRFAM-Sparky in your research, please cite:

Lee W, Tonelli M, Markley JL. NMRFAM-SPARKY: enhanced software for biomolecular NMR spectroscopy. *Bioinformatics*. 2015;31(8):1325-1327. [doi:10.1093/bioinformatics/btu830](https://doi.org/10.1093/bioinformatics/btu830)

## License

See the [LICENSE](LICENSE) file.

## AI disclosure

Claude Opus 5.5 (Anthropic) was used in December 2026 to help prepare these releases. It found and restored files missing from this repository (the bundled Python and seven programs), restored four interface labels and the manual missing from the Sparky 3.196 package, applied the development team's own fix to the installer's welcome banner (all copied unchanged from NMRFAM's own Sparky releases and source code), tested both releases on Ubuntu 18.04 to 24.04 and Rocky Linux 8 and 9, and drafted this README, including revised installation instructions based on those tests. All changes were reviewed and tested by NMRFAM staff before publishing. AI was not used to write or modify the Sparky software itself.
