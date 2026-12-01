# Configuring the Scope of Authorizable App Sandbox Directories
<!--Kit: Core File Kit-->
<!--Subsystem: Security-->
<!--Owner: @renzehua-->
<!--Designer: @renzehua; @huangjieliang; @zhanganxiang-->
<!--Tester: @leiyuqian-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=f3fe70068e9d696cc2687d4f8a1f3e6fd6aa58f5 translatedAt=2026-11-30T08:18:15.397Z nl=2 -->

## Configuring Sandbox Sharing Scopes

Starting from API version 23, the system supports configuring sandbox sharing scopes. Once you configure these scopes, the system checks them whenever your app [grants another app access to a file](share-app-file.md), whether sharing is initiated by a user or authorization is initiated by the app itself. Only authorizations for files within the configured scopes are allowed, preventing sensitive app data from being leaked. The configuration is written to the system when the app is installed and takes effect only on phones and tablets.

> **NOTE**
>
> Starting from API version 26.0.0, the configurable sharing scopes are expanded. Configure sharing scopes based on the latest supported range. The following configuration guide applies to version 26.0.0.
>
> If sharing scopes (`scopes`) are not configured, the system does not check the scopes and allows the corresponding file URIs to be shared by default.
>
> Configuring sharing scopes is recommended even if your app does not need to share files. Once scopes are configured, the default behavior changes from allowing all sharing to allowing sharing only within the configured scopes. To block all sharing for protection, configure a path that meets the format requirements but does not correspond to any actual sharing path.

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

2. Define a resource configuration file in the `resources/base/profile` directory in the development view. The default file name is `share_files.json`; you can use another name that complies with system naming rules, but it must match the file name configured in the `shareFiles` tag. Configure the sharing paths and permissions in the `scopes` tag.

Fields of the `scopes` tag:

| Name | Description | Type | Mandatory |
| -------- | -------- | -------- | -------- |
| path | Sharing path configuration. The first level of the path supports el1 to el5 encryption directories, and the second level supports only the following directories:<br/>- `base`<br/>- `distributedfiles`<br/>- `cloud`<br/>For detailed restrictions, see [Path Restrictions](#path-restrictions).<br/>**Since:** 26.0.0 | string | Mandatory when `scopes` is present |
| permission | Sharing path permission. The following values are supported:<br/>- `r`: read-only.<br/>- `r+w`: read-write.<br/>**Since:** 23 | string | Mandatory when `scopes` is present |

### Path Restrictions

1. Path depth restriction:
   - A single path must be configured with at least 2 levels, for example, `/el2/base`.
   - A single path can be configured with up to 10 levels, for example, `/el2/base/files/level4/level5/level6/level7/level8/level9/level10`.

2. Path quantity restriction:
   - Configured paths must not be duplicated, and a maximum of 20 paths can be configured.

3. Path format restriction:
   - The path must start with `/`. The characters `.`, `..`, and `\0` are not allowed, and the path must not end with `/`.

4. Parent-child directory restriction:
   - If a path is already configured, its child directories must not be configured.
   - For example, if `/el2/base/files` is configured, `/el2/base/files/documents` (a child directory of the configured path) must not be configured, but `/el2/base/cache` (which has no parent-child relationship with the configured path) is allowed.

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
> If the configuration changes during an app update, the system applies the new configuration. Persisted permissions that do not comply with the new configuration cannot be activated. Temporary permissions for files already shared remain unaffected.

### Troubleshooting

If sharing does not behave as expected, check the configuration at the following stages.

**Development and packaging**

DevEco Studio and the packaging tool statically validate the format and values of `scopes`, including path depth, path count, parent-child directory relationships, and character restrictions. If validation fails, the build reports an error. Correct the configuration file based on the build error message and try again.

**Runtime**

The system loads the sharing configuration when the app is installed or updated. To maintain compatibility with earlier system versions, if any path does not comply with the path restrictions, the system automatically clears all configured paths for the app, and sharing reverts to its unconfigured state. If sharing is blocked unexpectedly or is not blocked as expected, use hdc to filter the sandbox management service's system logs and identify the cause:

``` bash
hdc shell hilog | grep SandboxManagerShare
```

| Log Keyword | Cause and Recommended Action |
| ---------- | ---------- |
| TransAndSetToMapInner failed for bundle xxx, invalid path: yyy | A configured path is invalid. The log identifies the invalid path. Correct the configuration, then rebuild and reinstall the app. Otherwise, all configured paths for the app become invalid and cannot block sharing. |
| TransAndSetToMapInner failed for bundle xxx, exceeds limit | The number of paths exceeds the limit of 20. Reduce the number of configured paths. |
| json parse error | The JSON format is invalid. Check for syntax errors such as extra commas or missing quotation marks. |
| json size exceeds limit | The configuration exceeds the size limit of 5 MB. Reduce its size. |
| scopes is not an array / path is not a string / permission is not a string | The `scopes` structure or a field type is incorrect. Check the format of `share_files.json`. |
| path not allowed to set policy | The sharing request was blocked because the path is outside `scopes` or the requested permission exceeds the configured permissions. Paths are masked in the log. Compare the app's sharing request with the `scopes` configuration, then adjust the sharing path or expand `scopes` and its permissions. |
