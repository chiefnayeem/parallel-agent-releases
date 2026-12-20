# ParallelAgent — releases

Installers for [ParallelAgent](https://parallelagent.app), published here
so they have download URLs anyone can fetch. The source lives in a
private repository; only the builds are public.

Get the right one for your machine from **https://parallelagent.app/download**,
which resolves to the newest build automatically.

## Builds

| Platform | File |
| --- | --- |
| macOS (Apple Silicon) | `.dmg` |
| macOS (Intel) | `.dmg` |
| Windows | `.exe` |
| Linux | `.AppImage`, `.deb` |

## First launch

These builds are not signed or notarised, so both macOS and Windows
will warn about them. That is the absence of a certificate, not a
judgement about the file.

**macOS** says *"Apple could not verify ParallelAgent is free of
malware"*. Open **System Settings → Privacy & Security**, scroll to the
message about ParallelAgent, and click **Open Anyway**. You do this
once.

On macOS 14 and earlier you can instead right-click the app and choose
**Open**. That shortcut was removed in macOS 15 (Sequoia), where the
Privacy & Security route is the only one.

**Windows** shows *"Windows protected your PC"*. Click **More info**,
then **Run anyway**. Also once.

**Linux** has no equivalent step. Mark the AppImage executable
(`chmod +x`) and run it, or install the `.deb` with `apt install
./parallelagent_*.deb`.

## Issues

Please report problems at https://parallelagent.app/support.
