# Accessing the RDF-Active on Linux

The following instructions will show you how to access the RDF-Active by mounting it as a network drive on your Linux computer. To do this, you must be connected to the college network either directly or via [a private and secured remote connection](../../remoteaccess.md).

Please note that there may be some differences between Linux desktop environments which requires different steps. Instructions for some of the most common ones such as Ubuntu (with a Gnome environment) and Linux Mint (with a Cinnamon environment) have been provided here.

## Command-line: mount.cifs

The packages required to mount SMB shares using `mount.cifs` are not always installed by default. You may therefore need to install them before mounting the RDF-Active.

On Ubuntu, Linux Mint, and RHEL-based distributions, support for `mount.cifs` is provided by the `cifs-utils` package. If you encounter errors when attempting to mount the RDF-Active, check that this package is installed.

The following example shows how to mount an RDF-Active allocation from the Linux command line using `mount.cifs`:

```
sudo mount.cifs --verbose -o user=<username>,domainauto //rdf-active.ic.ac.uk/research/<faculty>/<department>/<researchgroup>/<allocation> /mnt/rdf_active/
```

Replace the values in angle brackets with the appropriate details for your account and allocation. The directory `/mnt/rdf_active/` is the local mount point and must already exist.

### Important considerations:

* **SMB protocol version**: Do not explicitly specify an SMB protocol version using the `vers=` option. Allow the client and server to negotiate the most appropriate supported version automatically.
* **Password security**: Avoid specifying your password directly on the command line using the `password=` option, as this could expose your credentials through your shell history or process listings. Instead, allow `mount.cifs` to prompt you for your password interactively.
* **Stored credentials**: If you need to mount the allocation automatically, consider using a credentials file with appropriately restricted permissions (for example, readable only by root). Never store passwords in scripts or configuration files that are accessible to other users.
* **Mount permissions**: Mounting a filesystem typically requires root privileges, so the example uses `sudo`.

## Gnome file browser: Gnome Files

The official file manager for Ubuntu is Gnome Files, formerly known as Nautilus. It relies on the Gnome Virtual File System (GVFS) to connect to SMB end points, such as the RDF-Active.

On Ubuntu and Mint you can provide support for this by making sure the `gvfs-backend` package is installed with a command like:

```
sudo apt install gvfs-backends
```

On RHEL-based operating systems you can instead install the `gvfs-smb` package with a command like:

```
yum install gvfs-smb
```

### Example: Ubuntu 24.04

1. Open the file manager (**Files**) by clicking on the icon.
2. Click **+ Other Locations** on the side pane.
3. Enter the **RDF-Active** path you wish to connect in the **Server Address** box:
    * To access the RDF-Active's "root" directory, the Linux path is `smb://rdf-active.ic.ac.uk/research/`
    * To access a specific storage allocation's directory, review the [Where are my files](./index.md#where-are-my-files) section to identify the allocation's path.
4. Select **Registered User**.
5. Enter your Imperial **username**.
6. Enter **ic.ac.uk** in **Domain**.
7. Enter your Imperial **Password**.
8. Click **Connect**.

## Cinnamon 

Cinnamon is Linux Mint's default desktop environment, originally developed as a fork of GNOME 3 to preserve the traditional desktop experience associated with GNOME 2.

### Example: Mint 22.2

1. Open the file manager (**Files**) by clicking the icon.
2. From the **File** menu, click **Connect to Server..**.
3. In the window that appears, use the menu to change the **Type** to **Windows share**.
4. Enter the following connection details:
    * **Server:** `rdf-active.ic.ac.uk`
    * **Share:** `research`
    * **Folder:** Either leave as "`/`" for the RDF-Active's "root" directory, or enter a specific storage allocation's path, which can be found with the [Where are my files](./index.md#where-are-my-files) section.
    * **Domain Name:** Enter `ic.ac.uk`
    * **User name** and **Password:** Enter your Imperial username and password.
5. Click **Connect**.