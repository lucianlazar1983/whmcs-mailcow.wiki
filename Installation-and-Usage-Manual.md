# MailCow Module for WHMCS - Installation and Usage Manual

This guide will help you install and configure the MailCow provisioning module for your WHMCS system.

## Table of Contents

1.  [Module Installation](#install)
2.  [Configuration in MailCow (Getting the API Key)](#config-mailcow)
3.  [Configuration in WHMCS](#config-whmcs)
4.  [Usage and Workflow](#usage)

## 1\. Module Installation

Installation is simple and only requires uploading the files to your server.

1.  Unzip the module archive.
2.  Upload the `mailcow` folder into the `/modules/servers/` directory of your WHMCS installation.

The final file structure should be:

`/whmcs/modules/servers/mailcow/mailcow.php`

## 2\. Configuration in MailCow (Getting the API Key)

To allow WHMCS to communicate with your MailCow server, you must generate an API key with the correct permissions.

1.  Log in to your MailCow admin panel.
2.  Navigate to **System -> Configuration**.
3.  Click on the **Access** tab at the top.
4.  Scroll down to the **API** section.
5.  In the **Read-Write Access** box, click the **"Add"** button.
6.  MailCow will generate a new API key. **Copy this key** to a safe place. It will be your "password" to connect WHMCS to MailCow.

**Important:** It is crucial to use an API key with **Read-Write** access. A Read-Only key will allow you to test the connection, but all creation, modification, or deletion actions will fail.

## 3\. Configuration in WHMCS

This section is divided into three parts: server configuration, creating a mandatory custom field, and configuring product options.

### 3.1 Server Configuration

1.  Log in to your WHMCS admin panel.
2.  Go to **Setup > Products/Services > Servers**.
3.  Click on **Add New Server**.
4.  Fill in the details:
    - **Name:** A name of your choice (e.g., MailCow Server 1).
    - **Hostname:** The hostname of your MailCow server (e.g., `mail.yourdomain.com`).
5.  In the **Server Details** section:
    - **Type:** Select **MailCow** from the list.
    - **Access Hash:** Paste the **Read-Write API key** you generated in MailCow here.
6.  If your MailCow server uses SSL (recommended), make sure to check the **Secure** box.
7.  Click **Test Connection** to verify that WHMCS can communicate with the server. If everything is correct, you will receive a success message.
8.  Click **Save Changes**.

### 3.2 Creating the Custom Field (Mandatory)

This field is essential for the module to function correctly. It is used internally to synchronize the domain administrator's username and must not be modified manually.

1.  Go to **Setup > Products/Services > Custom Fields**.
2.  Click **Add New Custom Field**.
3.  Fill in the fields as follows (it is crucial that the "Field Name" is exact):
    - **Field Name:** `mailcow_admin_username`
    - **Field Type:** `Text Box`
    - **Description:** `(Do not edit) Stores the current MailCow domain admin username.`
    - Check the **Admin Only** box.
4.  Ensure the "Show on Order Form" option is **not checked**.
5.  Click **Save Changes**.

**WARNING:** Never manually modify the value of this custom field on a client's service page. Changing this value will break the synchronization between WHMCS and MailCow for this domain administrator.

### 3.3 Product and Configurable Options Configuration

Now we will create the product your clients will purchase and the options to customize the packages.

1.  Go to **Setup > Products/Services > Products/Services** and create a new product.
2.  In the **Module Settings** tab, select **MailCow** as the module and choose the server you just configured.
3.  Go to **Setup > Products/Services > Configurable Options**.
4.  Create a new group (e.g., "MailCow Options") and assign it to your MailCow product.
5.  Within this group, create the following **Configurable Options** (the names must be exact):
    - **Total Domain Quota** (e.g., Dropdown with options like `5120|5 GB`, `10240|10 GB`).
    - **Max Mailboxes** (e.g., Dropdown with options like `5|5 Mailboxes`, `10|10 Mailboxes`).
    - **Max Aliases** (e.g., Dropdown with options like `10|10 Aliases`, `25|25 Aliases`).

**Note:** The "Mailbox Quota" value (the default quota for each new mailbox) is now fixed at **1024 MB** directly in the module at creation time and is no longer managed via a configurable option.

## 4\. Usage and Workflow

- **Account Creation:** When a new service is created (via the **Create** button), the module automatically generates a username and password for the domain administrator and saves them in the standard **Username** and **Password** fields of the service in WHMCS.
- **Password Change:** To change the administrator's password, modify the standard **Password** field of the service, click **Save Changes**, and then click the **Change Password** command button.
- **Username Change:** To change the administrator's username, modify the standard **Username** field, click **Save Changes**, and then click the **Change Username** command button.
- **Upgrade/Downgrade:** Modify the configurable options (e.g., from 5 GB to 10 GB) and then click the **Change Package** command button to apply the new limits on MailCow.
- **Suspend/Unsuspend/Terminate:** These actions are performed via the standard command buttons and will suspend/reactivate/delete both the domain and the associated domain administrator. Upon termination, the Username and Password fields will be automatically cleared.
