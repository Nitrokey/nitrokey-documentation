System Recovery
===============

The following describes the recovery process for the NetHSM system software.
These instructions are only applicable if the API is inoperable, e.g. not responding to API requests.
In the case of an operable API perform a `factory reset <administration.html#reset-to-factory-defaults>`__ instead.
Follow the instructions precisely to prevent any accidental deletion of data.

.. important::
   The system recovery only works if the GUID partition table (GPT) and the partitions itself on the disk are not corrupted.
   A corruption could be indicated by the following message during boot.

   .. code-block:: text

      Booting 'NetHSM automatic boot (USB or primary system)'

      GRUB: No valid configuration found on (usb0).
      GRUB: No valid configuration found on (ahci0,gpt1).

      GRUB: Booting failed. System will switch off in 10 second.

   If they are corrupted this instructions will result in a factory installation of the NetHSM system software.

The system recovery can be performed as follows.

.. tabs::

   .. tab:: NetHSM 2

      1. Download the installer image ending with ``installer.img.zip`` from the provided private download page.

         .. important::
            Download the installer image of the same version which was installed at the time of corruption.
            A downgrade, or upgrade skipping versions, is not supported.

      2. Unpack the installer image.

      3. Write the installer image to a USB flash drive.
         For this you could use the graphical tool `balenaEtcher <https://etcher.balena.io/>`__. On Linux you could also use the command line tool `dd`.
         Ignore any warning that a partition table is missing.

      4. Connect the USB flash drive to a USB port on the NetHSM.
         NetHSM can boot from the USB ports on the front of the machine and the four vertical stacked ones on the back of the machine.

         .. note::
            Some USB drives are incompatible with the NetHSM.
            This results in the NetHSM not recognizing them as a boot media.
            In case the NetHSM does not boot from the connected USB drive, try a different USB drive model.
            Best results are achieved with drives that have smaller capacities and USB 2.0 interface.

      5. Optionally: Connect a keyboard and monitor with the NetHSM.

      6. Make sure the system is turned off, but connected to power.

      7. Turn the NetHSM on by pressing the power button on the front.

      8. Now the software is going to be installed. Wait for ca. one minute until the NetHSM shuts down.
         Optionally, if you have a monitor connected: When you see the boot menu, select *NetHSM automatic boot (USB or primary system)* in the first menu
         and then *NetHSM Software Installer* in the second menu.

         .. warning::
            Do NOT select ``NetHSM Factory Reset - DELETES ALL DATA!`` from the menu.
            This will unrecoverable wipe the data on the disk.

   .. tab:: NetHSM 1

      1. Download the installer image ending with ``installer.img.zip`` from the provided private download page.

         .. important::
            Download the installer image of the same version which was installed at the time of corruption.
            A downgrade, or upgrade skipping versions, is not supported.

      2. Unpack the installer image.

      3. Make sure the machine is turned off, but connected to power.
         If it's running turn it off by holding down the power button on the front of the machine.

      4. Follow the instructions in the chapter `Remote Manamgent <remote-management.html>`__ to access the BMC.

      5. Mount the downloaded installer image by clicking in the menu on the left on **FRU: Hermes CFL (with TPM) Nitrokey Config** followed by **Virtual media** in the submenu.
         In the middle open the tab **usb0**, and click the button **Attach media**.

         .. figure:: ./images/system-recovery/bmc-usb-attach.png
            :alt: BMC menu to attach USB device

            BMC menu to attach USB device

         In the opening dialog choose **Stream local file via browser** as the **Transfer method**.
         Click the button **Browse...** and choose the downloaded installer image.
         Confirm the operation with the **Submit** button.

         .. figure:: ./images/system-recovery/bmc-usb-attach-image-selection.png
            :alt: BMC menu to select USB image

            BMC menu to select USB image

      6. In the menu on the left select **FRU: Hermes CFL (with TPM) Nitrokey Config**, and then **Remote KVM**.

      7. In the middle click the **Open a floating Remote KVM window** button, in the top right corner of the VGA output box.

         .. figure:: ./images/system-recovery/bmc-kvm-console.png
            :alt: BMC KVM console view

            BMC KVM console view

         This window will show you the graphical output of the NetHSM installer.
         Keep this second window open together with the main window from the BMC.

      8. Change to the view **Overview** from the top of the menu on the left.

      9. In the box with the title **FRU: Hermes CFL (with TPM) Nitrokey Config**, select **On** from the drop-down menu next to **Power**.
         Confirm with the **Apply** button.

         .. figure:: ./images/system-recovery/bmc-power-on.png
            :alt: BMC power up setting

            BMC power up setting

         In the previously opened **Remote KVM** window you can now see the installation wizard.

      10. The KVM window now shows the boot dialog.
          Confirm the selection of **NetHSM automatic boot (USB or primary system)** with the **Enter** key.

          .. figure:: ./images/system-recovery/bmc-kvm-system-software-boot-selection.png
             :alt: NetHSM boot selection in the BMC KVM console

             NetHSM boot selection in the BMC KVM console

          In the following dialog confirm the selection of **NetHSM Software Installer** with the **Enter** key.

          .. figure:: ./images/system-recovery/bmc-kvm-system-software-installation-selection.png
             :alt: NetHSM installer selection in the BMC KVM console

             NetHSM installer selection in the BMC KVM console

          .. warning::
             Do **NOT** select **NetHSM Factory Reset - DELETES ALL DATA!** from the menu. This will unrecoverable wipe the data on the disk.

          Wait for the installer to finish the recovery.
          The machine will automatically shutdown when the recovery is completed.

      11. Unmount the installer image by clicking in the menu on the left on **FRU: Hermes CFL (with TPM) Nitrokey Config** followed by **Virtual media** in the submenu.
          In the middle open the tab **usb0**, and click the button **Eject**.

          .. figure:: ./images/system-recovery/bmc-usb-eject.png
             :alt: BMC menu to eject USB device

             BMC menu to eject USB device

          In the opening dialog confirm the operation with the **Eject** button.

          .. figure:: ./images/system-recovery/bmc-usb-eject-selection.png
             :alt: BMC menu to eject USB image

             BMC menu to eject USB image

      12. Turn on the NetHSM by pressing the power button on the front.

You successfully performed a system recovery of the NetHSM.
