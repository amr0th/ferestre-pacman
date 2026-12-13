# Ferestre pacman repository

Arch and CachyOS packages of [Ferestre](https://github.com/amr0th/ferestre), x86_64.

## Install

Trust the signing key once, then add the repository to `/etc/pacman.conf`:

```sh
curl -fsSL https://raw.githubusercontent.com/amr0th/ferestre-pacman/main/ferestre.asc | sudo pacman-key --add -
sudo pacman-key --lsign-key F770AC42CAF0AB962B24C42DD25D63237A1A84F2
printf '\n[ferestre]\nServer = https://raw.githubusercontent.com/amr0th/ferestre-pacman/main/archlinux/$arch\n' | sudo tee -a /etc/pacman.conf
sudo pacman -Syu ferestre
```

After that, `sudo pacman -Syu` brings each new release.

The signing key is the one the [dnf repository](https://github.com/amr0th/ferestre-rpm) uses:

```
Ferestre packages <5495537+amr0th@users.noreply.github.com>
F770 AC42 CAF0 AB96 2B24  C42D D25D 6323 7A1A 84F2
```

## How it works

`archlinux/x86_64` holds the current release's package, signed, and the
signed database `ferestre.db`. Unlike dnf, pacman fetches packages from the
same place as the database, so the package lives here too; only the newest
release is kept. The package repackages the release tarball of
amr0th/ferestre, with the bundled Xodus client.

`packaging/pacman/build-pkg.sh` and `packaging/pacman/publish-repo.sh` in
amr0th/ferestre build the package and write it and the database here.
