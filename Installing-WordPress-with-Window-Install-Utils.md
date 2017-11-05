## Preinstallation

### Install IIS Features:
* Control Panel,
* All Control Panel Items,
* Click on **Programs and Features**,
* Click **Turn Windows features on or off**,
* Navigate to **World Wide Web Services**,
  * Enable IIS (not defined here),
  * Enable **CGI** (in **Appication Development Features** tree),
  * Enable **IP Security** (in **Security** tree).

### Web Platform Installer
Upgrade **Web Platform Installer** to latest version (minimum 5.0)

Using **Web Platform Installer** search and install
* PHP latest version,
* URL Rewrite.

### PowerShell
Launch PowerShell ISE as an administrator.  You may want to upgrade PowerShell.  I am using Powershell 5.1. You can find your version with the following command:
> $PSVersionTable.PSVersion

Powershell security policy may need to be changed. I executed the following:
> Set-ExecutionPolicy  -ExecutionPolicy RemoteSigned -Scope CurrentUser

### SQL
Launch SQL Server Management Studio (SSMS) as an administrator.  One is going to need a database to store the web content.  The database will connect as a specific database user.  This is a hold-over from My-SQL.
* Right click the instance,
* Select **Properties**,
* On the **Security** tab,
* Change from **Window Authentication mode** to **SQL Server and Window Authentication mode**.

Make sure the SA user account disabled, if you are changing this setting.

### Downloads
Download Project-Nami.
[https://github.com/ProjectNami/projectnami/](https://github.com/ProjectNami/projectnami/)

Download this project and extract to a local files system folder.
[https://github.com/PHuhn/ProjectNami-Windows-Install-Utils/](https://github.com/PHuhn/ProjectNami-Windows-Install-Utils/)

***

## Installation
### PowerShell
Launch PowerShell ISE as an administrator.  Navigate to this project's extracted folder using **cd** command (needs access to all content).  Execute the following commands, using your system values and your situational values.  The following examples pass all parameters, please review the **get-help <script> -full** for explanations of the parameters

> PS> .\website.ps1 -baseDir "C:\inetpub\" -siteName WP_Site01 -portNum "9001" -owner PNH -wordPress true

> PS> .\Create-DB-User-Parms.ps1 -server ".\SQLExpress" -dbName "WP_DB_01" -userName "WP01" -userPwd "!WP-AcEgIkMoQsUwY01!" -siteUser "NT AUTHORITY\IUSR"

### Paste WordPress into IIS
From the File Explorer, copy contents from Project-Nami download zip file and paste to IIS folder (from the above example _C:\inetpub\WP_Site01_ which is a combination of -baseDir and -siteName).

### wp-config.php
Create the wp-config.php file; I copy the wp-config-sample.php file and paste the file and rename to wp-config.php.  Edit the file wp-config.php with WordPad.  Copy and paste the displayed configuration snippet from the execution of **Create-DB-User-Parms.ps1** script.  Additionally, go to the following site and paste the results into the wp-config.php file **Authentication Unique Keys and Salts** section:

[https://api.wordpress.org/secret-key/1.1/salt/ ](https://api.wordpress.org/secret-key/1.1/salt/ )

### Launch
Launch the site with a browser (from the **website.ps1** example _http://localhost:9001_ from the -portNum parameter) and configure the initial user/administrator of the site.

### From the Admin Dashboard
#### Permalinks Settings
On the Dashboard select the **Settings** icon and select **Permalinks** option.  Set an appropriate restful URL style (this requires **URL Rewrite**).

Complete the **URL Rewrite** by coping the web.config file from the extracted **Window Install Utils** and paste into the IIS folder (from the above example _C:\inetpub\WP_Site01_ which is a combination of -baseDir and -siteName).

Verify that the Permalinks are working correctly by going to the About (for example) page.

## References
* Project Nami [https://github.com/ProjectNami/projectnami/](https://github.com/ProjectNami/projectnami/)
* Project Nami Windows Install Utilities [https://github.com/PHuhn/ProjectNami-Windows-Install-Utils/](https://github.com/PHuhn/ProjectNami-Windows-Install-Utils/)
* Installing on Microsoft IIS [https://codex.wordpress.org/Installing_on_Microsoft_IIS](https://codex.wordpress.org/Installing_on_Microsoft_IIS)
* Installing WordPress [https://codex.wordpress.org/Installing_WordPress](https://codex.wordpress.org/Installing_WordPress)
* Translate .htaccess Content to IIS web.config [https://docs.microsoft.com/en-us/iis/application-frameworks/install-and-configure-php-applications-on-iis/translate-htaccess-content-to-iis-webconfig](https://docs.microsoft.com/en-us/iis/application-frameworks/install-and-configure-php-applications-on-iis/translate-htaccess-content-to-iis-webconfig)
* Using Permalinks [https://codex.wordpress.org/Using_Permalinks](https://codex.wordpress.org/Using_Permalinks)
* My WordPress/Project-Nami Talk Slide Deck (PDF) - for my take on installing Project-Nami with and without my PowerShell utilities [https://sites.google.com/a/computersociety.org/default/clients/resources/WordPress-Nami-Configuring-V2-2Up.pdf](https://sites.google.com/a/computersociety.org/default/clients/resources/WordPress-Nami-Configuring-V2-2Up.pdf?attredirects=0)
