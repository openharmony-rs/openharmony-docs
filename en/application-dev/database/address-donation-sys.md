# Address Data Donation (ArkTS)
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @weixin_40768329-->
<!--Designer: @CynthiaYeh-->
<!--Tester: @logic42; @zhaofangyuan-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=6eaf6d2f79c1958f057872ee2937256addad6b0b translatedAt=2026-11-30T09:20:08.209Z nl=1 -->

## When to Use

In commute navigation scenarios, apps can use address data donation to subscribe to address data update events that use home and company locations as reference points, supporting data analysis for commuting scenarios.

Address data donation is supported since API version 26.1.0.

## Basic Concepts

- **Reference point**: home or company coordinates supplied when subscribing, used for distance comparisons and scenario matching.
- **Coordinate system**: the coordinate system of the reference point. WGS84 and GCJ02 are supported.
- **Navigation information**: navigation data returned by the system, including the start and end times of a navigation session, the coordinates of its origin and destination, and the bundle name of the navigation app.
- **Waypoint**: a point collected during navigation, containing a timestamp, latitude, and longitude. The waypoint array contains 0 to 64 elements.

## Constraints

- This capability is available only to system applications.
- This capability is supported only on phones. Calls on other device types return error [801](../reference/errorcode-universal.md#801-api-not-supported-on-some-devices).
- This capability supports only the stage model.
- Before using this capability, ensure that location is enabled on the device and that your app has requested the [ohos.permission.LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionlocation), [ohos.permission.APPROXIMATELY_LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionapproximately_location), and [ohos.permission.LOCATION_IN_BACKGROUND](../security/AccessToken/permissions-for-all-user.md#ohospermissionlocation_in_background) permissions.

## How to Develop

For the APIs used for address data donation, see [@ohos.data.dataFabricAddress (Address Data Donation) (System API)](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md).

1. Configure and request permissions.

   Request the [ohos.permission.LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionlocation), [ohos.permission.APPROXIMATELY_LOCATION](../security/AccessToken/permissions-for-all-user.md#ohospermissionapproximately_location), and [ohos.permission.LOCATION_IN_BACKGROUND](../security/AccessToken/permissions-for-all-user.md#ohospermissionlocation_in_background) permissions. All three permissions use [user_grant (User Authorization)](../security/AccessToken/app-permission-mgmt-overview.md#user_grant-user-authorization). For how to request permissions, see [Declaring Permissions](../security/AccessToken/declare-permissions.md) &gt; [Requesting User Authorization](../security/AccessToken/request-user-authorization.md).

2. Construct the API configuration parameters.

   Import the module and construct [DataFabricAddressParams](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#datafabricaddressparams) for a commute navigation scenario. The parameters include the business scenario type [BusinessScenario](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#businessscenario), operation type [ActionType](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#actiontype), and reference point information [LocationInfo](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#locationinfo) for home and company locations. Use [LabelName](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#labelname) to distinguish between the home and company reference points.

   ```ts
   import { dataFabricAddress } from '@kit.ArkData';

   let homePoint: dataFabricAddress.LocationPoint = {
     latitude: 39.908823,
     longitude: 116.397470
   };

   let companyPoint: dataFabricAddress.LocationPoint = {
     latitude: 39.905823,
     longitude: 116.420470
   };

   let homeInfo: dataFabricAddress.LocationInfo = {
     label: dataFabricAddress.LabelName.HOME,
     coordinateSystemName: dataFabricAddress.CoordinateSystemName.WGS84,
     locationPoint: homePoint
   };

   let companyInfo: dataFabricAddress.LocationInfo = {
     label: dataFabricAddress.LabelName.COMPANY,
     coordinateSystemName: dataFabricAddress.CoordinateSystemName.WGS84,
     locationPoint: companyPoint
   };

   let referenceInfo: dataFabricAddress.ReferenceLocationInfo = {
     actionType: dataFabricAddress.ActionType.SUBSCRIPTION,
     points: [homeInfo, companyInfo]
   };

   let params: dataFabricAddress.DataFabricAddressParams = {
     scenarioType: dataFabricAddress.BusinessScenario.SCENARIO_NAVIGATION_COMMUTE,
     locationInfo: referenceInfo
   };
   ```

3. Subscribe to address data update events.

   Call [onDataFabricAddress()](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#datafabricaddressondatafabricaddress) to subscribe and receive data processing results ([DataProcessingResponse](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#dataprocessingresponse)) in the callback.

   ```ts
   try {
     dataFabricAddress.onDataFabricAddress(params, (data: dataFabricAddress.DataProcessingResponse) => {
       if (data.code === dataFabricAddress.StatusCode.SUCCESS) {
         console.info(`onDataFabricAddress success, result: ${data.result}`);
       } else {
         console.error(`onDataFabricAddress failed, code: ${data.code}`);
       }
     });
   } catch (err) {
     console.error(`onDataFabricAddress failed, Code: ${err.code}, message: ${err.message}`);
   }
   ```

4. (Optional) Update the reference point coordinates.

   After subscription succeeds, if the user's home or company coordinates change, construct parameters with `actionType` set to `dataFabricAddress.ActionType.UPDATE` and call [onDataFabricAddress()](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#datafabricaddressondatafabricaddress) again.

   ```ts
   let updatedHomeInfo: dataFabricAddress.LocationInfo = {
     label: homeInfo.label,
     coordinateSystemName: homeInfo.coordinateSystemName,
     locationPoint: {
       latitude: 39.920000,
       longitude: 116.400000
     }
   };

   let updatedCompanyInfo: dataFabricAddress.LocationInfo = {
     label: companyInfo.label,
     coordinateSystemName: companyInfo.coordinateSystemName,
     locationPoint: {
       latitude: 39.907000,
       longitude: 116.422000
     }
   };

   let updateParams: dataFabricAddress.DataFabricAddressParams = {
     scenarioType: params.scenarioType,
     locationInfo: {
       actionType: dataFabricAddress.ActionType.UPDATE,
       points: [updatedHomeInfo, updatedCompanyInfo]
     }
   };

   try {
     dataFabricAddress.onDataFabricAddress(updateParams, () => {});
     console.info('update reference points success');
   } catch (err) {
     console.error(`update reference points failed, Code: ${err.code}, message: ${err.message}`);
   }
   ```

5. Unsubscribe from address data update events.

   When address data update events are no longer needed, call [offDataFabricAddress()](../reference/apis-arkdata/js-apis-data-dataFabricAddress-sys.md#datafabricaddressoffdatafabricaddress) to unsubscribe. You can omit `callback` when unsubscribing. If you pass `callback`, it must be the same callback used for subscription; otherwise, unsubscription fails.

   ```ts
   try {
     dataFabricAddress.offDataFabricAddress(params);
     console.info('offDataFabricAddress success');
   } catch (err) {
     console.error(`offDataFabricAddress failed, Code: ${err.code}, message: ${err.message}`);
   }
   ```
