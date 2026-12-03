# hot-oat

[![Check Shell Scripts](https://github.com/tonyskapunk/hot-oat/actions/workflows/shellcheck.yaml/badge.svg)](https://github.com/tonyskapunk/hot-oat/actions/workflows/shellcheck.yaml)
[![Release](https://img.shields.io/github/v/release/tonyskapunk/hot-oat?style=plastic)](../../releases)
[![License](https://img.shields.io/github/license/tonyskapunk/hot-oat?style=plastic)](/LICENSE)

![Logo of a bowl with oats, steam going out with a red circle in the back representing the sun](./assets/hot-oat.svg)

🔥🥣

A wrapper script to setup and run HOTP (Hash-based message authentication code One Time Password) and TOTP (Time-based One Time Password).

## Requirements and Optional Packages

### Required packages

- [openssl](http://www.openssl.org/)
- [oathtool](https://www.nongnu.org/oath-toolkit/) from EPEL

### Optional packages

- [qrencode](http://fukuchi.org/works/qrencode/) - QR generator
- [wl-clipboard](https://github.com/bugaevc/wl-clipboard) - Wayland clipboard copy tool (default)
- [xclip](http://sourceforge.net/projects/xclip)   - Server X clipboard

### Red Hat based

`oathtool` is available in [EPEL](https://docs.fedoraproject.org/en-US/epel/) follow the instructions there to install EPEL depending on your version and distribution

Required:

```Shell
dnf install -y oathtool
```

Optional:

```Shell
dnf install -y qrencode 
```

### Debian based

Required:

```Shell
apt update
apt install -y oathtool
```

Optional:

```Shell
apt update
apt install -y qrencode
```

### Arch Linux

Required:

```Shell
pacman -Sy --noconfirm oath-toolkit
```

Optional:

```Shell
pacman -Sy --noconfirm qrencode
```

## Install

Copy the script `hot-oat` to a directory in your path, e.g. `~/.local/bin`

## Usage

Create a HOTP namespace and print its QR code, then generate a password (the counter is increased on each run):

```Shell
hot-oat -g mynamespace
hot-oat mynamespace
```

Create a TOTP namespace instead with `-t`. The algorithm (`-a`) and digits (`-d`) given when creating it are saved and used for every password:

```Shell
hot-oat -t -a sha256 -d 8 -g mytotp
hot-oat mytotp
```

## Overriding defaults

These variables should be used to override the default values. Also, a config file can be placed under `~/.config/hot-oat.conf` to define custom values. See the example file [hot-oat.conf](./hot-oat.conf)

| Environment Name     | Default             | Description                                              |
|----------------------|---------------------|----------------------------------------------------------|
| HOT_OAT_COPY_TOOL    | wl-copy             | The command to use to copy the password to the clipboard |
| HOT_OAT_COPY_OPTIONS | -n -o               | The options to pass to the copy command                  |
| HOT_OAT_DIR          | `~/.config/hot-oat` | The directory where the key and counter are stored       |

### Examples

[![Demo setting up a HOTP and generating OTPs](./assets/gen-demo.gif)](https://asciinema.org/a/ujLAOqBXiaD8X6vUwTv1p2Wsu)

## Acknowledgments

- Thanks to [pierreblanc](https://github.com/pierreblanc) for the idea
