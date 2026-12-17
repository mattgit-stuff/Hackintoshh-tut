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
- Python: for tools to work properly 
- Rufus: tools to make your USB boot into Opencore

> [!NOTE]
> This guide work best for **x64 (64-Bit)** machine. If your machine is 32-bit or ARM. It's **not recommended** to follow this guide

### General Configuration

> [!NOTE] 
> These are general settings needed for macOS to boot. Depending on your motherboard or laptop, you **might need** to turn additional features on or off. If you get stuck, feel free to open a ticket in the **Issues** tab—I'm happy to help!

- **On Windows:** Turn off **Fast Startup** (in Control Panel) and **Hibernation**. This prevents Windows from locking your drives during disk partitioning and formatting later.
- **In the BIOS:**
+ **Disable:** Secure Boot, Fast Boot, and CSM (Legacy Boot).
+ **Enable / Set:** SATA Mode to AHCI and allow booting from external/USB devices.

> [!TIP]
> On some computers, you may need to manually change the boot order or use your BIOS boot menu key (like F12, F8, or Esc) to make sure the OpenCore USB drive loads first.

> [!NOTE] 
> You will need more than **50 GB of free disk space** (minimum for macOS Tahoe) for the installer to work properly. _(This guide was tested on a 256 GB SATA SSD with ~90+ GB allocated for macOS. After installation, macOS takes up around 30 GB without extra apps or data on macOS Tahoe 26.7.3)._

## 1: Preparing files for macOS
### 1.1 Installing Python
You need Python installed for tools like OpCore-Simplify to work. You can install it from the Microsoft Store, the official Python website, or use the installer included inside the .zip package:
1. Open the _EFI Setup_ folder and run _python-3.15.3-amd64.exe._
2. Follow the setup wizard and stick to the default settings.

> [!TIP] 
> If you want to skip the setup wizard and get straight to work, install Python directly from the **Microsoft Store** (no Microsoft account required).

### 2: OpCore-Simplify | Hardware report
OpCore-Simplify is a simple tool that builds your EFI automatically.
1. Go to **EFI Setup > OpCore-Simplify-main** and double-click **OpCore-Simplify.bat.**
2. It will check for updates and ask you to press **Enter** to restart. _(If the program doesn't reopen automatically, just run OpCore-Simplify.bat again)._

Now you will be greeted with the main menu:
<img width="1355" height="874" alt="Screenshot 2026-12-17 at 19 53 42" src="https://github.com/user-attachments/assets/ddf85e73-a97a-42e9-8a8e-12b568a543e8" />

_Colors, text, and options may vary slightly depending on your device and software version, but the layout should be the same._

**Press 1** on your keyboard (and press Enter if needed) to select **1. Select hardware report.**
In the next menu, **press E** to select E (and press Enter if needed), Export hardware report (recommended)

OpCore-Simplify will now export your hardware report—this may take a moment.

Once finished, you will see a list of your hardware (CPU, GPU, Audio, Wi-Fi, etc.) and your compatible macOS versions (e.g., Up to macOS 26 Tahoe).

<img width="1355" height="874" alt="Screenshot 2026-12-17 at 19 59 19" src="https://github.com/user-attachments/assets/874607d1-d3cb-4d53-bb27-420136a19a72" />

> [!TIP]
> For the best stability and compatibility, choose a macOS version **supported by all of your hardware**. For example, if your CPU supports macOS 26 Tahoe, but your Wi-Fi card only supports up to Sonoma 14, **choose Sonoma 14**. You can still pick the newest version, but unsupported hardware like Wi-Fi or speakers **may not work properly.**

Press **enter** to continue

Now you can select your macOS version
<img width="1355" height="874" alt="Screenshot 2026-12-17 at 20 05 44" src="https://github.com/user-attachments/assets/753ecddb-0f18-4426-9db9-6545adc1b563" />

- **Standard version:** Type the number next to the version you want. For example, for _25. macOS 26 Tahoe_, type 25.
- **Specific point release:** Type [_number_].[_minor_].[_patch_]. For example, for _macOS Tahoe 26.7.4_, type _25.7.4._
- **Default option Simply press Enter** if you aren't sure—this selects the **default version (macOS Ventura 13).**
OpCore-Simplify will now finish generating your hardware report. If it takes a little while, please be patient.

> [!TIP]
> If OpCore-Simplify asks you to select options for your Wi-Fi or audio and you aren't sure what to pick, just **press Enter** to use the recommended default.

### 1.3 OpCore-Simplify | Build EFI
Next, you will see a summary screen showing your selected macOS version and your Mac Model (which macOS uses to identify your PC as a real Mac).
**Press 6** on your keyboard (and press Enter if needed) to select and build your EFI.
<img width="1355" height="874" alt="Screenshot 2026-12-17 at 20 12 12" src="https://github.com/user-attachments/assets/34747b99-f793-46cc-b029-0331adfaee5f" />

OpCore-Simplify will now generate your macOS EFI folder. This will take a few minutes depending on your macOS version, PC speed, and internet connection—grab a snack or a drink while you wait!

> [!TIP]
> If it prompts you about audio or Wi-Fi configurations during the build, press Enter to accept the default recommendation for your hardware (or pick a specific version if you know what you need). 

> [!NOTE]
> Pay attention to the summary notes! If it mentions that your Wi-Fi or audio **"needs an app after install"** (such as HeliPort for Intel Wi-Fi), write down that app's name. You will need to install it once macOS finishes setting up—we will cover this later!

> [!TIP] 
> Once your EFI is done cooking, File Explorer will pop up automatically. For easy access later, **drag the generated EFI folder onto your Desktop.** _(You can also find it anytime inside Hackintoshh > EFI Setup > OpCore-Simplify-main > Results > EFI)._

You will now see a **"Before using EFI"** screen reminding you to map your USB ports so macOS can read your USB drives properly. Let's do that next!

### 1.4: USB Mapping
Open the **EFI Setup** folder from the .zip you extracted earlier.
Double-click **USBToolBox.exe** to run it—a command-style window will open, just like OpCore-Simplify.

