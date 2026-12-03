Remote Management
=================

.. tabs::
   .. tab:: NetHSM 2
      NetHSM 2 provides an ATX management board that allows to control the power management of the machine with a `PiKVM <https://pikvm.org>`__.
      Additionally, the PiKVM provides graphic output, keyboard input, and serial console access with a suitable serial adapter.

      .. note::
         The ATX management board was introduced in a later revision of NetHSM 2.
         If you have a machine without an ATX management board it's possible to upgrade the machine.
         To request an upgrade please contact the Nitrokey support.
         If you have a machine with an ATX management board but missing the PiKVM, you can buy it in the `Nitrokey shop <https://shop.nitrokey.com/shop/9025-ws-pikvm-v4-plus-869>`__.

      Please refer to the image below to identify the ATX management port.

      .. figure:: ./images/nethsm2-back-with-labels.svg
         :scale: 100
         :alt: Back side of the server

         Back side of the server

      Please refer to the official `PiKVM documentation <https://docs.pikvm.org/>`__ for the setup and configuration.
      Below you see the recommended cabling for PiKVM with NetHSM 2.

      .. figure:: ./images/nethsm2-pikvm-cabling.svg
         :scale: 100
         :alt: NetHSM 2 cabling with PiKVM

         NetHSM 2 cabling with PiKVM

   .. tab:: NetHSM 1
      NetHSM 1 is equipped with a Baseboard Management Controller (BMC).
      The BMC provides a web interface that is reachable over the BMC network port.

      The NetHSM 1 needs to be connected to power, and the power button on the back must be turned on for the BMC to work.

      Please refer to the image below to identify the BMC network port.

      .. figure:: ./images/nethsm1-back-with-labels.svg
         :scale: 100
         :alt: Back side of the server

         Back side of the server

      The BMC assigns itself the static IPv4 address ``192.168.1.10``.
      It also requests an address assignment over DHCP.

      Please find the default login credentials below.

      | Username: ``bmc_admin``
      | Password: ``8mCU$3r0nE``

      .. important::
         In case you encounter an unauthorized login error on the BMC web interface it can be one of the following issues.

         1. Username or password wrong.
         2. During factory reset the BMC generates a new TLS certificate.
            Some web browsers fail with connection errors when the certificate changes while the same window stays open.
            Close the web browser window and open a new one.
         3. The BMC software sometimes shows the issue that it doesn't accept an older session cookie which are still in the cache of the web browser.
            Clear the web browsers cache and try again.
