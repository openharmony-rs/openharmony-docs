# __ani_vm

## Overview

<!--Device-struct __ani_vm {...}--><!--Device-struct __ani_vm {...}-End-->

**System capability**: SystemCapability.ArkCompiler.ANI

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [const struct \_\_ani_vm_api](capi----ani-vm-api.md) \*c_api | <!--Device-const struct \_\_ani_vm_api *c_api--><!--Device-const struct \_\_ani_vm_api *c_api-End--> |
| ani_status DestroyVM()<br>    {<br>        return c_api->DestroyVM(this);<br>    }<br>    ani_status GetEnv(uint32_t version, ani_env \*\*result)<br>    {<br>        return c_api->GetEnv(this, version, result);<br>    }<br>    ani_status AttachCurrentThread(const ani_options \*options, uint32_t version, ani_env \*\*result)<br>    {<br>        return c_api->AttachCurrentThread(this, options, version, result);<br>    }<br>    ani_status DetachCurrentThread()<br>    {<br>        return c_api->DetachCurrentThread(this);<br>    } | <!--Device-ani_status DestroyVM() { return c_api->DestroyVM(this); } ani_status GetEnv(uint32_t version, ani_env **result) { return c_api->GetEnv(this, version, result); } ani_status AttachCurrentThread(const ani_options *options, uint32_t version, ani_env **result) { return c_api->AttachCurrentThread(this, options, version, result); } ani_status DetachCurrentThread() { return c_api->DetachCurrentThread(this); }--><!--Device-ani_status DestroyVM() { return c_api->DestroyVM(this); } ani_status GetEnv(uint32_t version, ani_env **result) { return c_api->GetEnv(this, version, result); } ani_status AttachCurrentThread(const ani_options *options, uint32_t version, ani_env **result) { return c_api->AttachCurrentThread(this, options, version, result); } ani_status DetachCurrentThread() { return c_api->DetachCurrentThread(this); }-End--> |


