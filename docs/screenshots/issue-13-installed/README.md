# Installed desktop QEMU evidence

These screenshots were taken on 2026-11-15 from an isolated QEMU test of
uncommitted installer work. A copy of an existing FoxynBSD development desktop
image was the source; the internal Ruby sequence copied it to a new 12 GiB UFS
GPT/UEFI disk, created a user and enabled the existing LoginWindow service. The
new disk was then booted alone with a QEMU standard VGA adapter. The first
screenshot shows LoginWindow before entering test credentials. The second shows
the desktop after graphical login; the test also observed `gershwin-session`
and `Workspace` running as the newly created user.

This is not a live ISO, a GUI-driven installation, a physical-hardware test, or
proof of logout, audio or all desktop applications. The code used for this
experiment was local and is not represented by this screenshots-only branch.
