<ul>
  <li>HAXM driver does not support emulating a 64-bit system image on Intel systems based on Core microarchitecture (Core, Core 2 Duo etc.). All systems based on Nehalem and beyond are supported (Core i3, Core i5 and Core i7 machines).</li>
  <li>If DriverVerifier is running on a Windows System on which HAXM is installed BSOD can happen during HAXM uninstall. Check the following link for more information from Microsoft. <a href="http://msdn.microsoft.com/en-us/library/windows/hardware/ff545448(v=vs.85).aspx">http://msdn.microsoft.com/en-us/library/windows/hardware/ff545448(v=vs.85).aspx</a>
  </li>
  <li>On Windows platform using sc query command on command line will show the driver to be in Running state even if VT is disabled in BIOS. The Android SDK gets this information from HAXM driver whether VT is enabled or not and displays it to user when the user starts to emulate a device. The information in the SDK is the most accurate information for the state of the HAXM driver.</li>
  <li>On Windows 8, 8.1 and 10, it is recommended to disable Hyper-V from Windows Features in order for the HAXM driver to properly function.</li>
  <li>On Windows, Avast Antivirus may interfere with HAXM and cause Android Emulator or QEMU to run very slowly. A workaround is to uncheck "Use nested virtualization where available" in Avast Settings &gt; Troubleshooting.</li>
  <li>On macOS, it is possible to downgrade to an older version of HAXM, but it is recommended to use the latest version.
  <li>On some Windows 10 systems where Intel SGX is enabled, especially laptops equipped with an 8th-generation Intel Core CPU and a Goodix fingerprint sensor, running HAXM-based virtual machines (e.g. Android Emulator) may result in a BSOD (<a href="https://github.com/intel/haxm/issues/68" rel="nofollow">#68</a>). A workaround is to disable the Goodix fingerprint sensor device in Device Manager.
</li>
</ul>
