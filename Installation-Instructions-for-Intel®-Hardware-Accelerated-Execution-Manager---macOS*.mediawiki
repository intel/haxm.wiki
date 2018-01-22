== Introduction ==
This document will guide you through installing the Intel® Hardware Accelerated Execution Manager (Intel® HAXM), a hardware-assisted virtualization engine (hypervisor) that uses Intel® Virtualization Technology (VT) to speed up Android* development.

== Prerequisites ==
Intel HAXM requires the Android* SDK to be installed (version 17 or higher). For more information, refer to the Android* developer website (<a href="https://developer.android.com/studio/index.html" target="_blank" rel="nofollow">https://developer.android.com/studio/index.html</a>).

== System Requirements ==
<strong>Hardware Requirements:</strong>
* Intel® processor with support for Intel® VT-x, Intel® EM64T (Intel® 64), and Execute Disable (XD) Bit functionality
* At least 4 GB of available RAM, 8 GB recommended
<strong>Supported Operating Systems:</strong>
* Mac* OS X* 10.10 (Yosemite) or higher, up to macOS* 10.12 (Sierra), and macOS 10.13 (High Sierra, which need setup as steps in below)
<strong><em>Important:</em></strong>

<strong>Before installing latest HAXM, the previous versions from 1.1.4 and below must be uninstalled using:</strong>

<code>sudo /System/Library/Extensions/intelhaxm.kext/Contents/Resources/uninstall.sh</code>

<em>Intel HAXM cannot be used on systems without an Intel processor, or with an Intel processor that lacks the hardware features described in the "Hardware Requirements" section above. To determine the capabilities of your Intel processor, visit</em>&nbsp;<a href="http://ark.intel.com/" target="_blank"><em>http://ark.intel.com/</em></a>

<em>Additionally, Intel HAXM can be used only with Android* x86 and x86_64 emulator images provided by Intel.</em>
<em>Intel HAXM cannot be used with ARM* Android* emulator images or non-Intel x86 or x86_64 Android* emulator images</em>.

== Downloading Intel® HAXM ==
<strong>Overview</strong>
	Intel HAXM can be installed either through the Android* SDK Manager (recommended), or manually, by downloading the installer from Intel's website.

<strong>Note:</strong> Intel HAXM does not currently check for updates automatically. To get the latest version, download the Intel HAXM package using the Android* SDK Manager (recommended) or from the <a href="https://software.intel.com/en-us/android" rel="nofollow">Intel® Developer Zone Android* developer site</a>.

<strong>Downloading Manually</strong>
# Go to <a href="https://software.intel.com/en-us/android" rel="nofollow">http://software.intel.com/en-us/android</a>.
# Choose the Intel HAXM installer package for your platform.
# Extract the installer and follow installation instructions for your platform.
<strong>Downloading through Android* SDK Manager</strong>
# Start the Android* SDK Manager.
# Under Extras, check the box next to Intel x86 Emulator Accelerator (HAXM). 		<img alt="Android* SDK Manager for Mac" src="https://raw.githubusercontent.com/wiki/intel/haxm/InstallationInstructionsMac_files/haxm-mac-android-sdk-manger.png" title="Android* SDK Manager for Mac">
# Click the "Install package…" button.
# Review the Intel Corporation license agreement. If you accept the terms, select Accept and click Install.
# The SDK Manager will download the installer to the "extras" directory, under the main SDK directory. Even though the SDK manager says "Installed" it actually means that the Intel HAXM executable was downloaded. <strong>You will still need to run the installer</strong> from the "extras" directory to finish installation.
# Run the installer inside the <sdk install location> /extras/intel/Hardware_Accelerated_Execution_Manager/ directory and follow the installation instructions for your platform.

== Installing standalone Intel® HAXM on macOS* ==
<strong>Warning: Intel® Hardware Accelerated Execution Manager (Intel® HAXM) installation will fail if your system does not meet the system requirements, including support for Intel® processor features, such as Intel® Virtualization Technology (Intel® VT).</strong>
# Download the installer package from <a href="https://software.intel.com/en-us/android" rel="nofollow">http://software.intel.com/en-us/android</a> or using the SDK Manager.
# Open the DMG file, then run the installer contained inside.
# If an older version Intel HAXM is already installed, you will see a notification dialog:<br><br><img alt="" height="440" src="https://raw.githubusercontent.com/wiki/intel/haxm/InstallationInstructionsMac_files/ss-mac-1-a.png" width="712"> Click "OK" to dismiss the dialog. Then you can either exit the installer, to keep your current version of Intel HAXM, or continue with installation and upgrade Intel HAXM.
# You will see a welcome screen:<br><img alt="" height="441" src="https://raw.githubusercontent.com/wiki/intel/haxm/InstallationInstructionsMac_files/ss-mac-2-a.png" width="711">
# Click "Continue"
# Select the drive where Intel HAXM will be installed, then click Continue.
# Once Intel HAXM is installed, click Close to exit the installer.<br><img alt="" height="441" src="https://raw.githubusercontent.com/wiki/intel/haxm/InstallationInstructionsMac_files/ss-mac-3-a.png" width="711">
Intel HAXM is now installed and ready to use.

To verify that Intel HAXM is running, open a terminal window and execute the following command:<pre class="code-simple">kextstat | grep intel</pre>If Intel HAXM is operating correctly, the command will show a status message indicating that the kernel extension named "<code>com.intel.kext.intelhaxm</code>" is loaded.

To stop or start Intel HAXM, use the following commands:

Stop:<pre class="code-simple">sudo kextunload –b com.intel.kext.intelhaxm
</pre><span>Start:</span><pre class="code-simple">sudo kextload –b com.intel.kext.intelhaxm</pre>
