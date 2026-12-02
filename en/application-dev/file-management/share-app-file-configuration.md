# Configuring Application Sandbox Directory Scopes for Access Grants
<!--Kit: Core File Kit-->
<!--Subsystem: Security-->
<!--Owner: @renzehua-->
<!--Designer: @renzehua; @huangjieliang; @zhanganxiang-->
<!--Tester: @leiyuqian-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=4793ec168a0b9a4092fc07786e4227a0d38b8f2a translatedAt=2026-12-02T08:48:50.384Z nl=1 -->

## Configuring Sandbox Sharing Scopes

From API version 23, the system supports sandbox sharing scope configuration. After configuration, when an app [grants other apps access to files](share-app-file.md), the system checks the grants against the configured scopes, including both user-initiated sharing and grants initiated by the app itself. Only grants for files within the configured scopes are allowed, preventing sensitive app data from being leaked. This configuration is written to the system when the app is installed and takes effect only on phones and tablets.

> **NOTE**
>
> Starting from API version 26.0.0, the configurable sharing scope is expanded. Configure the sharing scopes based on the latest scope. The following configuration guide applies to version 26.0.0.
>
> If no sharing scopes (`scopes`) are configured, the system does not check the scope and allows sharing of the corresponding file URI by default.
>
> Even if your app does not need to share files, you are advised to configure sharing scopes. This changes the default behavior from allowing all sharing to allowing sharing only within the configured scopes. To block all sharing for protection, configure a path that meets the format requirements but does not correspond to any actual sharing path.

1. Add the **shareFiles** tag to the **module** tag in the application module-level configuration file [src/main/module.json5](../quick-start/module-configuration-file.md):

   **shareFiles tag**

   ``` JSON5
   {
     "module": {
       // ...
       "shareFiles": "$profile:share_files", // Resource configuration, which points to the configuration file share_files.json defined in the profile.
       // ...
     }
   }
   ```

2. Define a resource configuration file in the `resources/base/profile` directory in the development view. The default file name is `share_files.json`. The file name can be changed to one that complies with system naming rules, but it must be consistent with the file name configured in the `shareFiles` tag. Configure the sharing paths and permissions in the `scopes` tag.

The fields in the `scopes` tag are described as follows:

| Property | Description | Data Type | Mandatory |
| -------- | -------- | -------- | -------- |
| path | Sharing path configuration. The first level of the path supports el1 to el5 encrypted directories, and the second level supports only the following directories:<br/>- `base`<br/>- `distributedfiles`<br/>- `cloud`<br/>For details about restrictions, see [Path Restrictions](#path-restrictions).<br/>**Since:** 26.0.0 | string | Mandatory when `scopes` exists |
| permission | Sharing path permission. The supported values are as follows:<br/>- `r`: read-only.<br/>- `r+w`: read and write.<br/>**Since:** 23 | string | Mandatory when `scopes` exists |

### Path Restrictions

1. Path depth restrictions:
   - A single path must be configured with at least 2 levels, for example, `/el2/base`.
   - A single path can be configured with up to 10 levels, for example, `/el2/base/files/level4/level5/level6/level7/level8/level9/level10`.

2. Path quantity restrictions:
   - Configured paths must not be duplicated, and a maximum of 20 paths can be configured.

3. Path format restrictions:
   - The path must start with `/`. The characters `.`, `..`, and `\0` are not allowed, and the path must not end with `/`.

4. Parent-child directory restrictions:
   - If a path is configured, its subdirectories must not be configured.
   - For example, if `/el2/base/files` is configured, `/el2/base/files/documents` (a subdirectory of the configured path) must not be configured, but `/el2/base/cache` (which has no parent-child relationship with the configured path) is allowed.

Example of `share_files.json` for configuring sharing scopes:

``` json
{
  "share_files": {
    "scopes": [
      {
        "path": "/el2/base/files",
        "permission": "r+w"
      },
      {
        "path": "/el3/distributedfiles/files/tmp",
        "permission": "r+w"
      }
    ]
  }
}
```

> **NOTE**
>
> If the configuration is modified during an app update, the new configuration takes effect. Persisted grants that do not meet the new configuration cannot be activated. Temporary grants for files already shared remain unaffected.

### Troubleshooting

If sharing behavior differs from what you expect, troubleshoot configuration issues at the following stages.

**Development and packaging**

DevEco Studio and the packaging tool perform static validation on the format and values of `scopes`, including path depth, path count, parent-child directories, and character restrictions. If validation fails, the build reports an error. Correct the configuration file based on the build error message and try again.

**Runtime**

The system loads the sharing configuration when the app is installed or updated. To maintain compatibility with earlier system versions, if any path does not comply with the path restrictions, the system automatically clears all configured paths for the app, returning sharing behavior to the unconfigured state. If sharing is blocked or blocking does not take effect, use `hdc` to filter the sandbox management service's system logs and identify the specific cause:

``` bash
hdc shell hilog | grep SandboxManagerShare
```

| Log Keyword | Cause and Recommended Action |
| ---------- | ---------- |
| TransAndSetToMapInner failed for bundle xxx, invalid path: yyy | A path in the configuration is invalid. The log identifies the invalid path. Correct the configuration, repackage the app, and reinstall it. Otherwise, all configured paths for the app become ineffective and do not block sharing. |
| TransAndSetToMapInner failed for bundle xxx, exceeds limit | The number of paths exceeds the limit of 20. Reduce the number of configured paths. |
| json parse error | The JSON format is invalid. Check the syntax for issues such as extra commas or missing quotation marks. |
| json size exceeds limit | The configuration exceeds the size limit of 5 MB. Reduce its size. |
| scopes is not an array / path is not a string / permission is not a string | The `scopes` structure or field types are incorrect. Check the format of `share_files.json`. |
| path not allowed to set policy | The sharing request is blocked because the path is outside `scopes` or the requested permissions exceed the configured permissions. Paths in the logs are masked. Compare the app's sharing request with the `scopes` configuration, and adjust the sharing path or expand the scopes and permissions. |
