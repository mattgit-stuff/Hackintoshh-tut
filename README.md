# Hackintoshh-tut
An easy, straightforward tutorial for anyone new to Hackintosh.

Hackintosh is a term combined from the words "Hack" and "Macintosh" (Apple's computer). It is a method you can use to install macOS on non-Apple devices, such as a normal Windows PC. Pretty cool, huh?

## Disclaimer:
There are many things that can go wrong with this process. **I am NOT RESPONSIBLE for any device damage, data loss, or anything else that happens.** This guide is strictly for **educational purposes.** Hackintosh violates Apple's Terms of Service because it involves installing macOS on non-Apple hardware.

> [!WARNING]
> Proceeding with this tutorial is completely at your own risk. Please read all instructions carefully before making any changes to your system.

> [!CAUTION] 
> **DO NOT LOG INTO YOUR APPLE ACCOUNT!** Logging into a Hackintosh (a non-Apple device) violates Apple's Terms and Conditions, which carries the risk of getting your account **banned or permanently losing access** to it. **It is strongly recommended NOT to use your main Apple Account.**

> [!NOTE]
> **Please back up all your important files first!** There is a real chance this process can cause data loss, prevent Windows from booting, trigger a recovery screen, or worse.

## Getting ready
Go to the [**Releases**](../../releases) tab on the right side of this page to download the `.zip` starter pack, which includes:
- OpCore-Simplify (lzhoang2801): Automatically scans your hardware and generates a customized EFI folder for your PC.
- USBToolBox: Maps your USB ports so macOS can read your USB drives and peripherals properly.
- OCAT (OCAuxiliaryTools): A visual editor to easily tweak and validate your config.plist and EFI files.
- OpenCore (macrecovery): The OpenCore bootloader package and script used to download official macOS recovery files.

### General Configuration

> [!NOTE] These are general settings needed for macOS to boot. Depending on your motherboard or laptop, you **might need** to turn additional features on or off. If you get stuck, feel free to open a ticket in the **Issues** tab—I'm happy to help!

- **On Windows:** Turn off **Fast Startup** (in Control Panel) and **Hibernation**. This prevents Windows from locking your drives during disk partitioning and formatting later.
- **In the BIOS:**
+ **Disable:** Secure Boot, Fast Boot, and CSM (Legacy Boot).
+ **Enable / Set:** SATA Mode to AHCI and allow booting from external/USB devices.

> [!TIP]
> On some computers, you may need to manually change the boot order or use your BIOS boot menu key (like F12, F8, or Esc) to make sure the OpenCore USB drive loads first.
