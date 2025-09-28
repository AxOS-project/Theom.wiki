Do you want to install Theom on an operation system other than AxOS? Well, there are two solutions. One being relatively easy **but a bit risky**, and the other being hard **but safer**. Both methods work only on **Arch based distros** because AxOS desktop environments are built in favour of Arch.

## Adding AxMirrors to pacman.conf

This is the **easy but risky** method. AxMirrors also contain packages that are not related to Theom and is built specifically for AxOS. However this is the easiest method because after adding AxMirrors to pacman.conf, you can just run `pacman -S theom`.

### Step-1: Adding to `/etc/pacman.conf`

**1.1** Open `/etc/pacman.conf`:

```bash
# use your preferred text editor
sudo nano /etc/pacman.conf
```

**1.2** Add the following lines in `/etc/pacman.conf`:

```ini
[axos]
SigLevel = Optional TrustedOnly
Server = https://www.axos-project.com/AxMirrors/$arch
```

### Step-2: Installing theom

Yeah, that is it. You can run `pacman -S theom` to install it now.

---

## Installing manually

This is the **hard but safe** method. You install Theom manually.

### Step-1: Downloading all packages

Checkout [deps.txt](https://raw.githubusercontent.com/AxOS-project/Theom/main/deps.txt) and download everything that is listed there. If something listed there isn't in the AUR, nor in official arch repos, then it will be from the AxMirrors. Visit [AxMirrors/x86_64](https://www.axos-project.com/AxMirrors/x86_64/index.html) and download it from there. Moreover, the `theom` package is also only in [AxMirrors/x86_64](https://www.axos-project.com/AxMirrors/x86_64/index.html). So you have to download it from there as well.

### Step-2: Installing packages downloaded from AxMirrors

Now that you have downloaded a lot of `.tar.gz` files from AxMirrors, it is time to install them. Just run the following command on each of this:

```bash
pacman -U <path/to/the/downloaded/file>
```