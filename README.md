# Hackintoshh-tut
An easy, straightforward tutorial for anyone new to Hackintosh. This guide help you dual booting macOS alongside Windows

Hackintosh is a term combined from the words "Hack" and "Macintosh" (Apple's computer). It is a method you can use to install macOS on non-Apple devices, such as a normal Windows PC. Pretty cool, huh?

> [!NOTE]
> This setup will currently take you to macOS desktop as an effort to publish this early. Any more step will be added shortly. Also english is not my second language, and these file might change overtime. Or there is a new way, I appreciate issue and support from you!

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

### 1.2: OpCore-Simplify | Hardware report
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
Now you'll see a interface

<img width="1205" height="718" alt="759900154-01030491-08fa-4bf4-b94c-1d4a2147cc39" src="https://github.com/user-attachments/assets/b3d67da8-be84-4526-8a3d-dbf672993bfe" />

Press **D** on the keyboard *(might require pressing Enter after)*
Now you will do a very simple process
1: Find a USB, thumb drive, cables, anything that can plug in your USB port
2: Wait 5 seconds, then plug it into other USB port
The software **Should** easily identify the port.
After you plug-in all the port. Follow on screen instruction to quit  the discover. You should see the home screen with big green **Loaded** text

<img width="1205" height="718" alt="Screenshot 2026-12-19 at 10 05 08" src="https://github.com/user-attachments/assets/7c2146c6-f9e4-4545-aa35-7d7268bc3682" />

Now press **S** to build kext *(might need to press enter after)*

<img width="521" height="203" alt="Screenshot 2026-12-19 at 10 05 32" src="https://github.com/user-attachments/assets/79911b10-5643-4bbc-8da7-841f95999d62" />

You should now see these options
Now press **K** to build kext *(might need to press enter after)*
It should be really fast, when it said done, press **B** *(might need to press Enter after)*

### 1.5 Kext modifications
Now you will see a file named **UTBMap.kext**, leave it there or copy to desktop
Now extract **USBToolBox-1.2.0-RELEASE**
You will found these folder

<img width="299" height="215" alt="image" src="https://github.com/user-attachments/assets/f45be471-469e-4967-bc71-f2b54e8b494d" />

Now open your **EFI folder** then go to **OC > Kext**
Paste **UTBMap.kext and USBToolBox.kext into the kext folder**

> [!NOTE]
> Even if it said there is duplicate, click **Replace all** to make sure the correct file is import

Now you should see **UTBMap.kext and USBToolBox.kext** in the **EFI > OC > Kext**

<img width="283" height="255" alt="image" src="https://github.com/user-attachments/assets/81858488-fa36-40d7-8eca-0a65701634d1" />

But we are not done yet, Opencore doesn't know there is new file. So next we gonna edit the config.plist file

### 1.6 Config.plist
Tired of Command Prompt or Powershell already? Don't worry this time we will use app with User Interface!

Extract the folder **OCAT-Win64** then open it
Find **OCAuxiliaryTools.exe**, double click then open it

<img width="1149" height="766" alt="image" src="https://github.com/user-attachments/assets/91ef411a-4ff0-4476-be3e-fba2c2417af9" />
You should see this screen

Now in the upper left corner, choose **File > Open** navigate to where you put your EFI. Then **OC > Config.plist** 

Select the **kernal** tab on the left
Now you should see this

<img width="1149" height="766" alt="image" src="https://github.com/user-attachments/assets/7f0ec01b-3bcc-442b-a1c1-056cc1d23825" />
In the right side, you should see a "+" plus sign
Navigate to the same **EFI > OC > Kext** then **select UTBMap.kext and USBToolBox.kext** you just add

> [!NOTE]
> Add folder **ONE BY ONE**

After you done adding, press the save icons. Then close the app

<img width="202" height="87" alt="image" src="https://github.com/user-attachments/assets/28879247-a419-4fff-a46c-180b8744b780" />

Now we will download the actual macOS installer 

### 1.7 Mac Recovery
Extract then open **Opencore-x.x.x.RELEASE**
Then : **Utilties > macrecovery**

Now you can see the address bar at the top of file explorer (the: Utilites > Macrecovery tab)
Press on that, then type **CMD**

Now you will see CMD or Powershell again, this is expected. 

Now in the same folder (macrecovery) there is a file called **recovery_url.text** double click it
Copy paste your desire OS version *Include the 'py'*

Paste into CMD or Powershell

Now it will download which can take a while. While it downloading, let's prepare the USB

### 1.8 USB Preparing
You're so close!
You're probably thinking you're so close to what. You're close to ready to boot macOS

Now, open **rufus.exe**

> [!CAUTION]
> This step will **COMPLETELY ERASE YOUR USB OR DRIVE. Please back up important file**

Now copy the exact formula

<img width="474" height="543" alt="image" src="https://github.com/user-attachments/assets/c9d2ec81-3d3e-49f2-9130-363da0a82cad" />

> [!TIP]
> On drive that larger than 32gb, select **Large FAT32 instead**
Then press **Format**
It should take a few seconds. Drink or eat something

### 1.9 Copy file to macOS
Now you're USB is done formatting and you have your macOS recovery (which start as **com.apple.recovery**)
Open your USB in File explorer and (optional) delete any Rufus file in it

Paste **EFI and com.apple.recovery** in it

Now you're done with macOS recovery

### Disk preparation
Before booting to macOS, disable **Fast startup and hibernation**
Now press Windows + X key and choose **Disk manegement**

> [!CAUTION]
> DO NOT TOUCH **EFI, Windows, Recovery** touch these and your computer might unable to boot 

[If you already have unallocated space, you can skip formatting] 
Choose **Unallocated space** or your simple volume, right click and click format

> [!WARNING]
> Format a volume will cause all your data **TO BE PERMANENTLY REMOVED, please back up important file**

[If you already have unallocated space, you can skip formatting] 
Format it to exFAT, then press ok

You should now see unallocated space, right click and press **create new simple volume**
Leave **atleast 50GB for macOS Tahoe or search on Google for minimum requirement**
After you're done. Close everything and save your work

### Part 1 Summary:
You should
✅️ Make your EFI
✅️ Mapped your USB
✅️ Import USB map
✅️ Reconfig the config.plist
✅️ Downloaded macOS
✅️ Format USB
✅️ Created space for macOS

## 2. Install macOS
### 2.1 Booting macOS
The excited part are here!
Now **Restart your computer**
The opencore bootloader should show up (with the blue background)
Select USB macOS installer (or something that isn't windows drive)
Press enter to boot

> [!TIP]
> If you don't see anything than Windows drive. Press space bar, that should reveal everything

Now you'll see a bunch line of text. **Don't worry it's normal, it's macOS Verbose boot**

### 2.2 Disk utility
Now you will boot into a menu with a square and 4 options. Like this
<img width="960" height="892" alt="image" src="https://github.com/user-attachments/assets/db9cbaef-8239-4a06-9628-490418655266" />

*Source: Support.apple.com*

**Choose disk utility**

> [!NOTE]
> If you're on laptop, you might have to force press down on your trackpad for the rest of the time until we reach desktop. This is normal but might be inconvenient 

Now look up the menu bar (where Apple logo and a bunch of menu sit there). Click "View" (you might need to press on trackpad to click this). Then select show everything

Under your drive name, which should be sitting on top. Select the drive that have the name you type ealier. 

> [!CAUTION]
> DO NOT SELECT THE DRIVE THAT LOOK FILED, HAVE FREE SPACE SIGNIFICANLY LESS OR NOT THE SAME SIZE AS YOU SET, THAT IS WINDOWS DRIVE

Click Erase 
> [!WARNING]
> Again, make sure this is not Windows

Name your drive again, then click on the format (click it even if it grey out) then select APFS. Then click erased

After that, you should see it successful with green check mark
Double check to make sure Windows is fine

#### Part 2.2 summary
You erased the drive and format it, you DID NOT DELETE Windows.

### 2.3 Install macOS
Now press Command + Q (Windows + Q) to quit our click the traffic light, red means close

> [!TIP]
> New to macOS? Traffic lights (the three button) in the left upper corner is how you minimize, close or maximize windows like on Windows. If you hover mouse over it, it will show icons. Red (X) = Close. Yellow (-) = Minimize windows, Greed (two arrows) = maximize to fill the screen

> [!TIP]
> On your keyboard, macOS command key is the Windows key, it might take some time to get used to

Choose install macOS [Name]
Agree to term & conditions, select the drive you just named and click continue

Don't have WIFI? There is 2 way to fix this
1: Click the Wifi icon in the upper right corner if your EFI support live Wifi.
2: If not, you can use an Android phone. Connect over USB. Don't allow access. Then select the notification something like (Charging device over USB) then choose USB tethering. Now your phone is an WIFi antenna

Wait for it to finish, should take a few minutes to hour.
Go do something, work, eat or have fun. The computer will stay there and done installing and sleeping wait for you to come back.

## 3. macOS setup
### 3.1 Setup your macOS
Go through everything, and skip anything unnecessary like Siri or Analytics, file Vault (you should disable FIleVault)

> [!CAUTION]
> Create a macOS local account and **DO NOT USE APPLE ACCOUNT. You might get permanently ban from your Apple Account**

Now you will see desktop

## 4. Post setup
### 4.1 Fixing trackpad
Settings > scroll to bottom (on macOS 12 or newer) or search for trackpad then turn off natrual scrolling

That's it! You just done installing macOS. 
More coming soon!
