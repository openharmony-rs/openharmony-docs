# Application Sandbox

<!--Kit: Core File Kit-->
<!--Subsystem: FileManagement-->
<!--Owner: @wangfenging -->
<!--Designer: @zl_startup-->
<!--Tester: @alien0208-->
<!--Adviser: @jinqiuheng-->
<!-- md-trans-meta sourceCommit=678f607895acfb5590ec161cc3d91634fe18aeb3 translatedAt=2026-12-02T08:51:35.968Z nl=1 -->

The application sandbox is an isolation mechanism used to prevent malicious data access through path traversal. With this mechanism, only the application sandbox directory is visible to an application.

- The system maps a dedicated application sandbox directory in the internal storage for each application. The application sandbox directory contains only the [application file directory](#application-file-directory-and-application-file-path) and the directory containing the minimum system files required for the running of the application.

- The application sandbox limits the scope of data visible to an application. By default, each application can access only its own application files and the system files required for its running. On the device platform where all files are mounted, the File Manager application can view the data stored by other applications under the **el2/base** directory.

- In each application sandbox directory, the application can save and process its application files in the application file directory, and can only read the system files and directories. To access user files, see [User File Overview](user-file-overview.md).

The following figure illustrates the file access mechanism in the application sandbox.

**Figure 1** File access mechanism in the application sandbox 
![Application sandbox file access relationship](figures/application-sandbox-file-access-relationship.png)

## Application Sandbox Directory and Application Sandbox Path

Under the application sandbox protection mechanism, an application is not aware of the existence and location of other applications' or users' data directories, except its own application file directory. In addition, the directories visible to all applications are isolated by permission and file path mount isolation, forming an independent path view and shielding the actual physical path:

- As shown in the following figure, the application sandbox mechanism minimizes the number of directories and files visible to a common application (third-party application). In addition, the directories and file paths visible to a common application are different from those visible to a system process. The path of a file or folder in the application sandbox directory visible to a common application is called the application sandbox path.

<!--RP1-->
- The hdc shell environment is equivalent to the system process view. Therefore, the application sandbox path is different from the physical path displayed on the hdc for debugging. For details about the mappings, see [Mappings Between Application Sandbox Paths and Physical Paths](#mappings-between-application-sandbox-paths-and-physical-paths).
<!--RP1End-->

- Physical paths and application sandbox paths do not have a one-to-one mapping. Fewer paths are visible in the application sandbox than from a system process. Some physical paths visible to a debugging process have no corresponding path in the application's sandbox directory.

**Figure 2** Different directory views to processes and applications 
![Application sandbox path](figures/application-sandbox-path.png)

## Application File Directory and Application File Path

The application sandbox directory consists of the application file directory and system file directory.

The system file directory visible to an application is preset by OpenHarmony.

The following figure shows the application file directory structure. The path of a file or a directory in the application file directory is called the application file path. Each file path has different attributes and features.

**Figure 3** Application file directory structure 
![Application file directory structure](figures/application-file-directory-structure.png)

> **NOTE**
>
> - Do not use file paths made up of directory names before the level-4 directories in the figure above. Otherwise, incompatibility issues may occur in later app versions due to changes in application file paths.
> - Use **Context** to obtain the application file paths, including but not limited to the directories highlighted in green in **Figure 3**. For details about how to obtain the context and application file paths, see [Context (Stage Model)](../application-models/application-context-stage.md).

1. Level 1 directory **data/**: root directory of app files.

2. Level 2 directory **storage/**: directory for persistent files of the application.

3. Third-level directories **el1/** to **el5/**: different file encryption types.

    Encryption Level 1 (EL1):
     - All files are protected on the device. After the device is powered on, users can access the files protected by EL1 without identity authentication. This method is not recommended unless otherwise required.
     - The ciphertext stolen from the storage device cannot be decrypted offline.

    Encryption Level 2 (EL2):
     - EL2 builds on EL1 by protecting files until the first user authentication after the device is powered on. Files protected by EL2 become accessible after this authentication and remain accessible until the device is powered off. This is the recommended default for applications.
     - Files cannot be read by attackers if the phone is lost after power-off.

    Encryption Level 3 (EL3):
     - Files can be created but cannot be read when the screen is locked, which is different from EL4. This mode is not required unless otherwise specified.

    Encryption Level 4 (EL4):
     - On the basis of EL2, files are protected when the device screen is locked. In this case, data protected by EL4 cannot be accessed. This mode is not required unless otherwise specified.
     - Files cannot be read by attackers if the device is stolen with screen locked.

    Encryption Level 5 (EL5):
     - EL5 builds on EL2 by providing file protection when the device is locked. After the screen is locked, data protected by EL5 becomes inaccessible when certain conditions are met, while new files can still be created, read, and written. Use this mode only when specifically required.
     - EL5 directories are not generated by default unless the permissions for access to the EL5 database are configured. For details, see [Using an EL5 Database (ArkTS)](../database/encrypted-estore-guidelines.md)

   > **NOTE**
   >
   > Unless otherwise required, store application data in the **el2** encrypted directory to help ensure data security. Files that must be accessible before the first user authentication, such as clock, alarm, and wallpaper files, need to be stored in the device-level encrypted area (**el1**).
   >
   > For details about switching the encryption level of application file directories, see [Obtaining and Modifying Encryption Levels](../application-models/application-context-stage.md#obtaining-and-modifying-encryption-levels).

4. Level 4 and level 5 directories:

   The application's global data is stored in the **distributedfiles** directory and **files**, **cache**, **preferences**, and **temp** in **base**. You can use **ApplicationContext** to obtain the application file paths of these directories.

   Files of an OpenHarmony Ability Package (HAP) are stored in the **haps/** directory. You can use **UIAbilityContext**, **AbilityStageContext**, and **ExtensionContext** to obtain application file paths related to a HAP. When a HAP is uninstalled, the files in the **haps/** directory are automatically deleted, without affecting the files in application-level directories. During development, an application contains one or more HAPs. For details, see [Application Package Structure in Stage Model](../quick-start/application-package-structure-stage.md).

   The following table describes the application file paths and their lifecycle.

   **Table 1** Application file paths

   | Folder Name| Context Attribute Name| Type| Description|
   | -------- | -------- | -------- | -------- |
   | bundle | [bundleCodeDir](../application-models/application-context-stage.md#obtaining-application-file-paths) | Installation file path | Directory where the app's HAP resource packages reside after app installation; cleaned up upon app uninstallation.<br>Do not access resource files by concatenating paths. Use the relevant APIs of [@ohos.resourceManager (Resource Management)](../reference/apis-localization-kit/js-apis-resource-manager.md) to access resources.<br>The directory can be used for storing the app's code resource data, which mainly includes HAP resource packages installed with the app, reusable library files, and plugin resources. The code resource data stored under this path can be used for dynamic loading.|
   | base | NA | Directory for the device's files| Directory for storing persistent data on the device (the directory is cleared when the application is uninstalled). The subdirectories include **files/**, **cache/**, **temp/**, and **haps/**.<br>You are not advised to store high-risk information such as cookies, passwords, and tokens in plaintext in this directory.|
   | database | [databaseDir](../application-models/application-context-stage.md#obtaining-application-file-paths) | Database directory| Directory in **el2** for saving the files operated by the distributed database service.<br>This directory is cleared when the application is uninstalled.<br>This directory can be used to store the application's private database data, such as database files, in distributed scenarios only.|
   | distributedfiles | [distributedFilesDir](../application-models/application-context-stage.md#obtaining-application-file-paths) | Distributed file path | Directory for storing distributed files under el2 encryption conditions. Files placed in this directory can be directly accessed across devices in a distributed manner; cleaned up upon app uninstallation.<br>The directory can be used for storing data in app distributed scenarios, which mainly includes app multi-device shared files, app multi-device backup files, and app multi-device group collaboration files. Storing such data under this path makes the app more suitable for multi-device usage scenarios.<br> **Note:** The **.remote_share** directory under **distributedfiles** is created and managed by the system. Do not create or manipulate it.<br>The **distributedfiles** directory supports direct operations on files on other devices. Do not delete files in this directory arbitrarily. For details, see [Sharing and Accessing Files Across Devices](file-access-across-devices.md).|
   | files | [filesDir](../application-models/application-context-stage.md#obtaining-application-file-paths) | Application file directory| Directory for saving the application's persistent files on the device.<br>This directory is cleared when the application is uninstalled.<br>You can place the application's private data, including persistent files, images, media files, and log files, in this directory. The data is stored in this directory to ensure privacy, security, and permanent validity.|
   | cache | [cacheDir](../application-models/application-context-stage.md#obtaining-application-file-paths) | Application cache file directory| Directory for caching the downloaded files of the application or saving the cache files regenerated on the device.<br>This directory is automatically cleared when the size of the **cache** directory reaches the quota or the system storage space reaches a certain threshold. End users can also clear this directory by using a system space management application. The application needs to check whether a file still exists and determine whether to cache the file again. This directory is cleared when the application is uninstalled.<br>You can place the cached data of the application, including offline data, cached images, database backup, and temporary files, in this directory. Data stored in this directory may be automatically deleted by the system. Therefore, do not store important data in this directory.|
   | preferences | [preferencesDir](../application-models/application-context-stage.md#obtaining-application-file-paths) | Preferences file directory| Directory for saving common application configuration and user preferences managed by ArkData APIs on the device.<br>This directory is cleared when the application is uninstalled. For details about how to make preferences data persistent, see [Persisting Preferences Data](../database/data-persistence-by-preferences.md).<br>You can place application preferences data, including preference files and configuration files, in this directory. This directory applies to storing only a small amount of data.|
   | temp | [tempDir](../application-models/application-context-stage.md#obtaining-application-file-paths) | Temporary file directory| Directory for saving the files generated and required during the application's runtime on the device. <br>This directory is cleared when the application exits.<br>You can place temporarily generated data of the application, including cached database data and images, temporary log files, downloaded application installation packages, in this directory. The data stored in this directory can be deleted immediately after being used.|

## Mappings Between Application Sandbox Paths and Physical Paths

The read and write operations performed on an application sandbox directory are eventually performed on the files in the physical directory after address conversion. The following table lists their mappings.

| Application Sandbox Path| Physical Path|
| -------- | -------- |
| /data/storage/el1/bundle | Application installation package directory:<br> **/data/app/el1/bundle/public/&lt;PACKAGENAME&gt;**<br>**Note:** An Extension application running in an independent sandbox does not have a separate installation package directory. It uses the installation package directory of the application to which it belongs. |
| /data/storage/el1/base | Application directory of encryption level 1.<br> **/data/app/el1/&lt;USERID&gt;/base/&lt;VARIABLEPACKAGENAME&gt;** |
| /data/storage/el2/base | Application directory of encryption level 2.<br> **/data/app/el2/&lt;USERID&gt;/base/&lt;VARIABLEPACKAGENAME&gt;** |
| /data/storage/el1/database | Database directory of the application under **el1/**.<br> **/data/app/el1/&lt;USERID&gt;/database/&lt;VARIABLEPACKAGENAME&gt;** |
| /data/storage/el2/database | Database directory of the application under **el2/**.<br> **/data/app/el2/&lt;USERID&gt;/database/&lt;VARIABLEPACKAGENAME&gt;** |
| /data/storage/el2/distributedfiles | Distributed data directory with an account under **el2/**.<br> **/mnt/hmdfs/&lt;USERID&gt;/account/merge_view/data/&lt;PACKAGENAME&gt;**<br>**Note:** This directory always uses the application bundle name regardless of the application type. Do not replace it with a prefixed directory name. |

The placeholders in the physical paths are defined as follows:

| Placeholder | Description | Example |
| -------- | -------- | -------- |
| &lt;USERID&gt; | ID of the current user, starting from 100 and incrementing. Used in the base, database, and distributedfiles directories. | 100 |
| &lt;PACKAGENAME&gt; | Application bundle name. Used in the distributedfiles directory and in the replacement values below. | com.example.demo |
| &lt;VARIABLEPACKAGENAME&gt; | Path placeholder for the actual directory name used by the application in the physical path, not a code variable or configuration item. Used in the base and database directories. See the replacement rules below. | +clone-1+com.example.demo |
| &lt;EXTENSIONPATH&gt; | moduleName-extensionName. Used in the Extension application replacement value for &lt;VARIABLEPACKAGENAME&gt;. For details about running an application in an independent Extension sandbox, see [ExtensionAbility Component](../application-models/extensionability-overview.md). | entry-BackupExtension |
| &lt;INDEX&gt; | App clone index, starting from 1 and incrementing. Used in the app clone replacement value. | 1 |
| &lt;ACCOUNTID&gt; | Account ID (AccountId) of an atomic service, dynamically generated and passed in by the system at runtime. The example is illustrative only; use the value in the actual sandbox path on the device. Used in the atomic service replacement value for &lt;VARIABLEPACKAGENAME&gt;. | 0EDE86D2F2AE4DE02E4DB085BF8F204CEC3E4CB5A7E482E25B6D4CF5D4E97EB4+com.atomicservice.6917594172732814448 |

The replacement rules for &lt;VARIABLEPACKAGENAME&gt; vary by application type:

| Application Type | Value of &lt;VARIABLEPACKAGENAME&gt; |
| -------- | -------- |
| Regular application | &lt;PACKAGENAME&gt; |
| App clone | `+clone-<INDEX>+<PACKAGENAME>` |
| Atomic service | `+auid-<ACCOUNTID>+<PACKAGENAME>` |
| Extension application running in an independent sandbox | `+extension-<EXTENSIONPATH>+<PACKAGENAME>` |

> **NOTE**
>
> The `+auid-`, `+clone-`, and `+extension-` prefixes in the replacement values are fixed prefixes used by the system to construct directory names, not variables. Like `+`, they are part of the directory name. For example, an app clone with &lt;USERID&gt; set to 100, &lt;INDEX&gt; set to 1, and &lt;PACKAGENAME&gt; set to com.example.demo has the base directory /data/app/el2/100/base/+clone-1+com.example.demo.
