# ParallelAgent — releases

Installers for [ParallelAgent](https://parallelagent.app), published here
so they have download URLs anyone can fetch. The source lives in a
private repository; only the builds are public.

Get the right one for your machine from **https://parallelagent.app/download**,
which resolves to the newest build automatically.

## Builds

| Platform | File |
| --- | --- |
| macOS (Apple Silicon) | `-arm64.dmg` |
| macOS (Intel) | `.dmg` |
| Windows | `.exe` |
| Linux | `.AppImage`, `.deb` |

## First launch

These builds are not signed or notarised, so macOS and Windows will
warn about them. That is the absence of a certificate, not a judgement
about the file.

**macOS** says *"Apple could not verify ParallelAgent is free of
malware"*. Open **System Settings → Privacy & Security**, scroll to the
message about ParallelAgent, and click **Open Anyway**. You do this
once.

On macOS 14 and earlier you can instead right-click the app and choose
**Open**. That shortcut was removed in macOS 15 (Sequoia), where the
Privacy & Security route is the only one.

**Windows** shows *"Windows protected your PC"*. Click **More info**,
then **Run anyway**. Also once.

## Linux

**Debian and Ubuntu: use the `.deb`.** Double-click it, or:

```sh
sudo apt install ./parallelagent_*.deb
```

`apt`, not `dpkg -i` — `dpkg` installs the package and leaves its
dependencies unresolved. The `.deb` puts ParallelAgent in your
applications menu.

**Everywhere else: the AppImage.** It has to be marked executable
first. Double-clicking one that is not gets you *"There is no
application installed for AppImage files"*, which looks like a broken
download and is really a missing permission bit:

```sh
chmod +x ParallelAgent-*.AppImage
./ParallelAgent-*.AppImage
```

If it still does nothing, Ubuntu 22.04 and later ship without the
library AppImages need:

```sh
sudo apt install libfuse2
```

Or use the `.deb` and skip the problem entirely.

## Issues

Please report problems at https://parallelagent.app/support.
