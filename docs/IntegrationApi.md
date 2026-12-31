# IntegrationApi

All URIs are relative to *https://yourbaseurl.talon.one*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**activateLoyaltyPoints**](IntegrationApi.md#activateloyaltypoints) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/activate_points | Activate loyalty points |
| [**bestPriorPrice**](IntegrationApi.md#bestpriorpriceoperation) | **POST** /v1/best_prior_price | Fetch best prior price |
| [**createAudienceV2**](IntegrationApi.md#createaudiencev2) | **POST** /v2/audiences | Create audience |
| [**createCouponReservation**](IntegrationApi.md#createcouponreservation) | **POST** /v1/coupon_reservations/{couponValue} | Create coupon reservation |
| [**createReferral**](IntegrationApi.md#createreferral) | **POST** /v1/referrals | Create referral code for an advocate |
| [**createReferralsForMultipleAdvocates**](IntegrationApi.md#createreferralsformultipleadvocates) | **POST** /v1/referrals_for_multiple_advocates | Create referral codes for multiple advocates |
| [**deleteAudienceMembershipsV2**](IntegrationApi.md#deleteaudiencemembershipsv2) | **DELETE** /v2/audiences/{audienceId}/memberships | Delete audience memberships |
| [**deleteAudienceV2**](IntegrationApi.md#deleteaudiencev2) | **DELETE** /v2/audiences/{audienceId} | Delete audience |
| [**deleteCouponReservation**](IntegrationApi.md#deletecouponreservation) | **DELETE** /v1/coupon_reservations/{couponValue} | Delete coupon reservations |
| [**deleteCustomerData**](IntegrationApi.md#deletecustomerdata) | **DELETE** /v1/customer_data/{integrationId} | Delete customer\&#39;s personal data |
| [**deleteLoyaltyTransactionsFromLedgers**](IntegrationApi.md#deleteloyaltytransactionsfromledgers) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/delete_transactions | Delete customer\&#39;s transactions from loyalty ledgers |
| [**generateLoyaltyCard**](IntegrationApi.md#generateloyaltycard) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/cards | Generate loyalty card |
| [**getCustomerAchievementHistory**](IntegrationApi.md#getcustomerachievementhistory) | **GET** /v1/customer_profiles/{integrationId}/achievements/{achievementId} | List customer\&#39;s achievement history |
| [**getCustomerAchievements**](IntegrationApi.md#getcustomerachievements) | **GET** /v1/customer_profiles/{integrationId}/achievements | List customer\&#39;s available achievements |
| [**getCustomerInventory**](IntegrationApi.md#getcustomerinventory) | **GET** /v1/customer_profiles/{integrationId}/inventory | List customer data |
| [**getCustomerRewards**](IntegrationApi.md#getcustomerrewards) | **GET** /v1/customer_profiles/{integrationId}/rewards | List customer\&#39;s rewards |
| [**getCustomerSession**](IntegrationApi.md#getcustomersession) | **GET** /v2/customer_sessions/{customerSessionId} | Get customer session |
| [**getEventV3**](IntegrationApi.md#geteventv3) | **GET** /v3/events/{integrationId} | Get advanced event |
| [**getLoyaltyBalances**](IntegrationApi.md#getloyaltybalances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/balances | Get customer\&#39;s loyalty balances |
| [**getLoyaltyCardBalances**](IntegrationApi.md#getloyaltycardbalances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/balances | Get card\&#39;s point balances |
| [**getLoyaltyCardPoints**](IntegrationApi.md#getloyaltycardpoints) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/points | List card\&#39;s unused loyalty points |
| [**getLoyaltyCardTransactions**](IntegrationApi.md#getloyaltycardtransactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/transactions | List card\&#39;s transactions |
| [**getLoyaltyProgramProfilePoints**](IntegrationApi.md#getloyaltyprogramprofilepoints) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/points | List customer\&#39;s unused loyalty points |
| [**getLoyaltyProgramProfileTransactions**](IntegrationApi.md#getloyaltyprogramprofiletransactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/transactions | List customer\&#39;s loyalty transactions |
| [**getReservedCustomers**](IntegrationApi.md#getreservedcustomers) | **GET** /v1/coupon_reservations/customerprofiles/{couponValue} | List customers that have this coupon reserved |
| [**integrationGetAllCampaigns**](IntegrationApi.md#integrationgetallcampaigns) | **GET** /v1/integration/campaigns | List all running campaigns |
| [**integrationRewardsCatalog**](IntegrationApi.md#integrationrewardscatalog) | **GET** /v1/rewards/catalog | List rewards in the catalog |
| [**integrationUpdateLoyaltyCard**](IntegrationApi.md#integrationupdateloyaltycard) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/update | Update loyalty card |
| [**joinLoyaltyProgram**](IntegrationApi.md#joinloyaltyprogram) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/join | Join customer profile to loyalty program |
| [**linkLoyaltyCardToProfile**](IntegrationApi.md#linkloyaltycardtoprofile) | **POST** /v2/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/link_profile | Link customer profile to card |
| [**reopenCustomerSession**](IntegrationApi.md#reopencustomersession) | **PUT** /v2/customer_sessions/{customerSessionId}/reopen | Reopen customer session |
| [**returnCartItems**](IntegrationApi.md#returncartitems) | **POST** /v2/customer_sessions/{customerSessionId}/returns | Return cart items |
| [**syncCatalog**](IntegrationApi.md#synccatalog) | **PUT** /v1/catalogs/{catalogId}/sync | Sync cart item catalog |
| [**trackEventV2**](IntegrationApi.md#trackeventv2) | **POST** /v2/events | Track event |
| [**trackEventV3**](IntegrationApi.md#trackeventv3) | **POST** /v3/events | Track advanced event |
| [**unlinkLoyaltyCardFromProfile**](IntegrationApi.md#unlinkloyaltycardfromprofile) | **POST** /v2/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/unlink_profile | Unlink customer profile from a loyalty card |
| [**unlockReward**](IntegrationApi.md#unlockreward) | **POST** /v1/rewards/{rewardId}/unlock | Unlock a reward |
| [**updateAudienceCustomersAttributes**](IntegrationApi.md#updateaudiencecustomersattributes) | **PUT** /v2/audience_customers/{audienceId}/attributes | Update profile attributes for all customers in audience |
| [**updateAudienceV2**](IntegrationApi.md#updateaudiencev2) | **PUT** /v2/audiences/{audienceId} | Update audience name |
| [**updateCustomerProfileAudiences**](IntegrationApi.md#updatecustomerprofileaudiences) | **POST** /v2/customer_audiences | Update multiple customer profiles\&#39; audiences |
| [**updateCustomerProfileV2**](IntegrationApi.md#updatecustomerprofilev2) | **PUT** /v2/customer_profiles/{integrationId} | Update customer profile |
| [**updateCustomerProfilesV2**](IntegrationApi.md#updatecustomerprofilesv2) | **PUT** /v2/customer_profiles | Update multiple customer profiles |
| [**updateCustomerSessionV2**](IntegrationApi.md#updatecustomersessionv2) | **PUT** /v2/customer_sessions/{customerSessionId} | Update customer session |



## activateLoyaltyPoints

> ActivateLoyaltyPointsResponse activateLoyaltyPoints(loyaltyProgramId, activateLoyaltyPoints)

Activate loyalty points

Activate points when a defined action occurs.  You can activate pending points using one of the following parameters: - &#x60;sessionId&#x60;: Activates all points earned in the specified session.  - &#x60;transactionUUIDs&#x60;: Activates points earned in the transactions specified by the  given UUIDs.  

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { ActivateLoyaltyPointsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The identifier for the loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // ActivateLoyaltyPoints | body
    activateLoyaltyPoints: {transactionUUIDs=[8f1a8d7c-9c3e-4a5e-9f0d-2c5f7a3b1cde, 12b3c456-78d9-4e0f-a1b2-3456789abcde]},
  } satisfies ActivateLoyaltyPointsRequest;

  try {
    const data = await api.activateLoyaltyPoints(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | The identifier for the loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **activateLoyaltyPoints** | [ActivateLoyaltyPoints](ActivateLoyaltyPoints.md) | body | |

### Return type

[**ActivateLoyaltyPointsResponse**](ActivateLoyaltyPointsResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## bestPriorPrice

> Array&lt;BestPriorPrice&gt; bestPriorPrice(bestPriorPriceRequest)

Fetch best prior price

Returns the best prior price based on price records (historical price data) for the specified SKUs within a defined timeframe.  For more information, see the [docs](https://docs.talon.one/docs/dev/integration-guides/best-prior-price). 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { BestPriorPriceOperationRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // BestPriorPriceRequest | body
    bestPriorPriceRequest: ...,
  } satisfies BestPriorPriceOperationRequest;

  try {
    const data = await api.bestPriorPrice(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **bestPriorPriceRequest** | [BestPriorPriceRequest](BestPriorPriceRequest.md) | body | |

### Return type

[**Array&lt;BestPriorPrice&gt;**](BestPriorPrice.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Ok |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createAudienceV2

> Audience createAudienceV2(newAudience)

Create audience

Create an audience. The audience can be created directly from scratch or can come from third party platforms.  &gt; [!note] Audiences can also be created from scratch via the Campaign Manager. See the [docs](https://docs.talon.one/docs/product/audiences/creating-audiences).  To create an audience from an existing audience from a [technology partner](https://docs.talon.one/docs/dev/technology-partners/overview):  1. Set the &#x60;integration&#x60; property to &#x60;mparticle&#x60;, &#x60;segment&#x60; etc., depending on a third-party platform. 1. Set &#x60;integrationId&#x60; to the ID of this audience in a third-party platform.  To create an audience from an existing audience in another platform:  1. Do not use the &#x60;integration&#x60; property. 1. Set &#x60;integrationId&#x60; to the ID of this audience in the 3rd-party platform.  To create an audience from scratch, only set the &#x60;name&#x60; property.  Once you create your first audience, audience-specific rule conditions are enabled in the Rule Builder. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { CreateAudienceV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // NewAudience | body
    newAudience: {"name":"VIP Customers","description":"Customers with high lifetime value and frequent purchases","sandbox":false,"createdIn3rdParty":false},
  } satisfies CreateAudienceV2Request;

  try {
    const data = await api.createAudienceV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **newAudience** | [NewAudience](NewAudience.md) | body | |

### Return type

[**Audience**](Audience.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **409** | Conflict. An Audience with this ID already exists for this integration. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createCouponReservation

> CouponWithReservations createCouponReservation(couponValue, couponReservations)

Create coupon reservation

Create a coupon reservation for the specified customer profiles on the specified coupon.  You can also create a reservation via the Campaign Manager using the [Create coupon code reservation](https://docs.talon.one/docs/product/rules/effects/using-effects#reserving-a-coupon-code) effect.  &gt; [!note] **Note** &gt; - If the **Reservation mandatory** option was selected when creating the &gt;   specified coupon, the endpoint creates a **hard** reservation, meaning only users who have &gt;   this coupon code reserved can redeem it. &gt; &gt;   Otherwise, the endpoint creates a **soft** reservation, meaning the coupon &gt;   is associated with the specified customer profiles (they show up when using &gt;   the [List customer data](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/getCustomerInventory) &gt;   endpoint), but any user can redeem it. &gt; &gt;   This can be useful, for example, to display a _coupon wallet_ for customers &gt;   when they visit your store. &gt; - If the **Coupon visibility** option was selected when creating the &gt;   specified coupon, the coupon code is implicitly soft-reserved for all customers, and the code &gt;   will be returned for all customer profiles in the [List customer &gt;   data](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/getCustomerInventory) endpoint. &gt; - This endpoint overrides the coupon reservation limit set when &gt;   [the coupon is created](https://docs.talon.one/docs/product/campaigns/coupons/creating-coupons).  To ensure that coupons cannot be reserved after the reservation limit is reached, use the [Create coupon code reservation](https://docs.talon.one/docs/product/rules/effects/using-effects#reserving-a-coupon-code) effect in the Rule Builder and the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint.  To delete a reservation, use the [Delete reservation](https://docs.talon.one/integration-api#tag/Coupons/operation/deleteCouponReservation) endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { CreateCouponReservationRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `SUMMER25%OFF` as `SUMMER25%25OFF`. 
    couponValue: couponValue_example,
    // CouponReservations | body
    couponReservations: ...,
  } satisfies CreateCouponReservationRequest;

  try {
    const data = await api.createCouponReservation(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **couponValue** | `string` | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;SUMMER25%OFF&#x60; as &#x60;SUMMER25%25OFF&#x60;.  | [Defaults to `undefined`] |
| **couponReservations** | [CouponReservations](CouponReservations.md) | body | |

### Return type

[**CouponWithReservations**](CouponWithReservations.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createReferral

> Referral createReferral(newReferral)

Create referral code for an advocate

Creates a referral code for an advocate. The code will be valid for the referral campaign for which is created, indicated in the &#x60;campaignId&#x60; parameter, and will be associated with the profile specified in the &#x60;advocateProfileIntegrationId&#x60; parameter as the advocate\&#39;s profile.  &gt; [!note] Any [referral limits](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-budgets#referral-limits) &gt; set are ignored when you use this endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { CreateReferralRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // NewReferral | body
    newReferral: ...,
  } satisfies CreateReferralRequest;

  try {
    const data = await api.createReferral(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **newReferral** | [NewReferral](NewReferral.md) | body | |

### Return type

[**Referral**](Referral.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## createReferralsForMultipleAdvocates

> CreateReferralsForMultipleAdvocates201Response createReferralsForMultipleAdvocates(newReferralsForMultipleAdvocates, silent)

Create referral codes for multiple advocates

Creates unique referral codes for multiple advocates. The code will be valid for the referral campaign for which it is created, indicated in the &#x60;campaignId&#x60; parameter, and one referral code will be associated with one advocate using the profile specified in the &#x60;advocateProfileIntegrationId&#x60; parameter as the advocate\&#39;s profile.  &gt; [!note] Any [referral limits](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-budgets#referral-limits) &gt; set are ignored when you use this endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { CreateReferralsForMultipleAdvocatesRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // NewReferralsForMultipleAdvocates | body
    newReferralsForMultipleAdvocates: ...,
    // string | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional)
    silent: silent_example,
  } satisfies CreateReferralsForMultipleAdvocatesRequest;

  try {
    const data = await api.createReferralsForMultipleAdvocates(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **newReferralsForMultipleAdvocates** | [NewReferralsForMultipleAdvocates](NewReferralsForMultipleAdvocates.md) | body | |
| **silent** | `string` | Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [Optional] [Defaults to `&#39;yes&#39;`] |

### Return type

[**CreateReferralsForMultipleAdvocates201Response**](CreateReferralsForMultipleAdvocates201Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **201** | Created |  -  |
| **204** | No Content |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteAudienceMembershipsV2

> deleteAudienceMembershipsV2(audienceId)

Delete audience memberships

Remove all members from this audience. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { DeleteAudienceMembershipsV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The ID of the audience.
    audienceId: 789,
  } satisfies DeleteAudienceMembershipsV2Request;

  try {
    const data = await api.deleteAudienceMembershipsV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **audienceId** | `number` | The ID of the audience. | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteAudienceV2

> deleteAudienceV2(audienceId)

Delete audience

Delete an audience.  &gt; [!warning] This endpoint also removes any associations recorded between a customer profile and this audience.  &gt; [!note] Audiences can also be deleted via the Campaign Manager. See the [docs](https://docs.talon.one/docs/product/audiences/managing-audiences#deleting-an-audience).  The audience isn\&#39;t deleted if any experiment variant uses it. The response identifies each blocking experiment by its Campaign Manager path. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { DeleteAudienceV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The ID of the audience.
    audienceId: 789,
  } satisfies DeleteAudienceV2Request;

  try {
    const data = await api.deleteAudienceV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **audienceId** | `number` | The ID of the audience. | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |
| **409** | Conflict. The audience is used by one or more experiments. Each &#x60;errors[].source.resource&#x60; value contains the Campaign Manager path of a blocking experiment.  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteCouponReservation

> deleteCouponReservation(couponValue, couponReservations)

Delete coupon reservations

Remove all the coupon reservations from the provided customer profile integration IDs and the provided coupon code. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { DeleteCouponReservationRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `SUMMER25%OFF` as `SUMMER25%25OFF`. 
    couponValue: couponValue_example,
    // CouponReservations | body
    couponReservations: ...,
  } satisfies DeleteCouponReservationRequest;

  try {
    const data = await api.deleteCouponReservation(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **couponValue** | `string` | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;SUMMER25%OFF&#x60; as &#x60;SUMMER25%25OFF&#x60;.  | [Defaults to `undefined`] |
| **couponReservations** | [CouponReservations](CouponReservations.md) | body | |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteCustomerData

> deleteCustomerData(integrationId)

Delete customer\&#39;s personal data

Delete all attributes on the customer profile and on entities that reference this customer profile.  &gt; [!warning] **Warning** &gt; - Customer data is deleted from all Applications in the &gt;   [environment](https://docs.talon.one/docs/product/applications/overview#application-environments) &gt;   that the API key belongs to. For example, if you use this endpoint with an API key that belongs &gt;   to a sandbox Application, customer data will be deleted from all sandbox Applications. &gt;   This is because customer data is shared between Applications from the same environment. &gt; - To preserve performance, we recommend avoiding deleting customer data &gt;   during peak-traffic hours. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { DeleteCustomerDataRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\'s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 
    integrationId: integrationId_example,
  } satisfies DeleteCustomerDataRequest;

  try {
    const data = await api.deleteCustomerData(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationId** | `string` | The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## deleteLoyaltyTransactionsFromLedgers

> deleteLoyaltyTransactionsFromLedgers(loyaltyProgramId, integrationId, deleteLoyaltyTransactionsRequest)

Delete customer\&#39;s transactions from loyalty ledgers

Delete a customer\&#39;s transactions in all loyalty ledgers or a specified ledger.  &gt; [!note] To retrieve loyalty transaction logs for a specific customer in a given loyalty program, &gt; use the [List customer\&#39;s loyalty transactions](https://docs.talon.one/integration-api#tag/Loyalty/operation/getLoyaltyProgramProfileTransactions) &gt; endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { DeleteLoyaltyTransactionsFromLedgersRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\'s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 
    integrationId: integrationId_example,
    // DeleteLoyaltyTransactionsRequest
    deleteLoyaltyTransactionsRequest: ...,
  } satisfies DeleteLoyaltyTransactionsFromLedgersRequest;

  try {
    const data = await api.deleteLoyaltyTransactionsFromLedgers(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **integrationId** | `string` | The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | [Defaults to `undefined`] |
| **deleteLoyaltyTransactionsRequest** | [DeleteLoyaltyTransactionsRequest](DeleteLoyaltyTransactionsRequest.md) |  | |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## generateLoyaltyCard

> LoyaltyCard generateLoyaltyCard(loyaltyProgramId, generateLoyaltyCard)

Generate loyalty card

Generate a loyalty card in a specified [card-based loyalty program](https://docs.talon.one/docs/product/loyalty-programs/card-based/card-based-overview).  To link the card to one or more customer profiles, use the &#x60;customerProfileIds&#x60; parameter in the request body.  &gt; [!note] **Note** &gt; - The number of customer profiles linked to the loyalty card cannot exceed &gt;   the loyalty program\&#39;s &#x60;usersPerCardLimit&#x60;. To find the program\&#39;s limit, use &gt;   the [Get loyalty program](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyProgram) &gt;   endpoint. &gt; - If the loyalty program has a defined code format, it will be used for the &gt;   loyalty card identifier. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GenerateLoyaltyCardRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // GenerateLoyaltyCard | body
    generateLoyaltyCard: ...,
  } satisfies GenerateLoyaltyCardRequest;

  try {
    const data = await api.generateLoyaltyCard(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **generateLoyaltyCard** | [GenerateLoyaltyCard](GenerateLoyaltyCard.md) | body | |

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCustomerAchievementHistory

> GetCustomerAchievementHistory200Response getCustomerAchievementHistory(integrationId, achievementId, progressStatus, startDate, endDate, pageSize, skip)

List customer\&#39;s achievement history

Retrieve the full progress history of a customer in a specific achievement, including all past and current periods of a recurring achievement.  Each entry represents one progress period the customer has started (&#x60;inprogress&#x60;, &#x60;completed&#x60;, or &#x60;expired&#x60;) and includes progress details such as &#x60;progressTrackerId&#x60;, &#x60;progress&#x60;, &#x60;status&#x60;, &#x60;startDate&#x60;, &#x60;completionDate&#x60;, and &#x60;endDate&#x60;. If the customer has never started the achievement, &#x60;data&#x60; is empty.  Results are sorted by &#x60;startDate&#x60; in descending order (most recent first).  &gt; [!note] Use this endpoint to audit or display a customer\&#39;s progress across &gt; past and current periods of a single achievement. To list all achievements &gt; available to a customer, including achievements they have not started yet, &gt; along with each achievement\&#39;s configuration and current-period progress &gt; only, use the [List customer\&#39;s available achievements](https://docs.talon.one/integration-api#tag/Achievements/operation/getCustomerAchievements) &gt; endpoint instead. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetCustomerAchievementHistoryRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    integrationId: integrationId_example,
    // number | The achievement identifier. 
    achievementId: 789,
    // Array<'inprogress' | 'completed' | 'expired'> | Filter by the customer\'s progress status in each period: - `inprogress`: The customer has started the achievement in that period and has not yet reached the target. - `completed`: The customer reached the target in that period. - `expired`: The period ended before the customer reached the target.  (optional)
    progressStatus: ...,
    // Date | Filter results to only include progress periods that started on or after this RFC3339 timestamp (`startDate` >= value).  (optional)
    startDate: 2013-10-20T19:20:30+01:00,
    // Date | Filter results to only include progress periods that end on or before this RFC3339 timestamp (`endDate` <= value).  (optional)
    endDate: 2013-10-20T19:20:30+01:00,
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
  } satisfies GetCustomerAchievementHistoryRequest;

  try {
    const data = await api.getCustomerAchievementHistory(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationId** | `string` | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | [Defaults to `undefined`] |
| **achievementId** | `number` | The achievement identifier.  | [Defaults to `undefined`] |
| **progressStatus** | `inprogress`, `completed`, `expired` | Filter by the customer\&#39;s progress status in each period: - &#x60;inprogress&#x60;: The customer has started the achievement in that period and has not yet reached the target. - &#x60;completed&#x60;: The customer reached the target in that period. - &#x60;expired&#x60;: The period ended before the customer reached the target.  | [Optional] [Enum: inprogress, completed, expired] |
| **startDate** | `Date` | Filter results to only include progress periods that started on or after this RFC3339 timestamp (&#x60;startDate&#x60; &gt;&#x3D; value).  | [Optional] [Defaults to `undefined`] |
| **endDate** | `Date` | Filter results to only include progress periods that end on or before this RFC3339 timestamp (&#x60;endDate&#x60; &lt;&#x3D; value).  | [Optional] [Defaults to `undefined`] |
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `1000`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |

### Return type

[**GetCustomerAchievementHistory200Response**](GetCustomerAchievementHistory200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCustomerAchievements

> GetCustomerAchievements200Response getCustomerAchievements(integrationId, campaignIds, achievementIds, achievementStatus, currentProgressStatus, pageSize, skip)

List customer\&#39;s available achievements

Retrieve the achievements available to a customer and their current progress in each. Use this endpoint, for example, to build an achievements page where customers can browse achievements and track their progress.  An achievement is returned if it is connected to the Application and referenced in a rule of a running campaign, whether or not the customer has started it. By default, only active achievements are returned. To include scheduled achievements, use the &#x60;achievementStatus&#x60; parameter.  Each achievement appears only once, with the customer\&#39;s progress in the current period. The response does not include progress from past periods of recurring achievements. When a period ends, the achievement\&#39;s entry shows the customer\&#39;s progress in the new period, or &#x60;not_started&#x60; if the customer has not made progress in it yet.  To retrieve the customer\&#39;s progress in all past and current periods of an achievement, use the [List customer\&#39;s achievement history](https://docs.talon.one/integration-api#tag/Achievements/operation/getCustomerAchievementHistory) endpoint. Future periods have no progress, so neither endpoint returns them.  Results are sorted by achievement ID in ascending order.  &gt; [!note] The [List customer data](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/getCustomerInventory) &gt; endpoint also returns achievement data when &#x60;achievements&#x3D;true&#x60;, but with a &gt; different scope and structure: &gt; - It returns only the achievements the customer has started, completed, or &gt;  that have expired for them, one entry per progress record. Achievements the &gt;  customer has not started are not returned. &gt; - The results cannot be filtered or paginated. &gt; &gt; Use this endpoint when you need the customer\&#39;s achievement progress &gt; together with other customer data, such as loyalty or coupons, in a single request. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetCustomerAchievementsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update   themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    integrationId: integrationId_example,
    // Array<string> | Filter by one or more Campaign IDs, separated by a comma. Only achievements referenced in at least one rule of the specified running campaigns are returned.  **Note:** If no campaigns are specified, data for all running campaigns in the Application is returned.  (optional)
    campaignIds: ...,
    // Array<string> | Filter by one or more Achievement IDs, separated by a comma.  **Note:** If no achievements are specified, data for all the achievements in the Application is returned.  (optional)
    achievementIds: ...,
    // Array<'active' | 'scheduled'> | Filter by the status of the achievement:  - `active`: Currently open for participation (`fixedStartDate` is not   set or in the past, and `endDate` is not set or in the future). - `scheduled`: Starts in the future (`fixedStartDate` is in the future).  **Note:** If not specified, only `active` achievements are returned.  (optional)
    achievementStatus: ...,
    // Array<'inprogress' | 'completed' | 'not_started'> | Filter by the customer\'s current progress status in the achievement:  - `inprogress`: The customer has started the achievement in the current   period and has not yet reached the `target`. - `completed`: The customer has reached the `target` in the current   period. - `not_started`: The customer has not started the achievement yet, or   the previous period of a recurring achievement has ended and they have   not made progress in the new period yet.  (optional)
    currentProgressStatus: ...,
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
  } satisfies GetCustomerAchievementsRequest;

  try {
    const data = await api.getCustomerAchievements(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationId** | `string` | The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update   themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | [Defaults to `undefined`] |
| **campaignIds** | `Array<string>` | Filter by one or more Campaign IDs, separated by a comma. Only achievements referenced in at least one rule of the specified running campaigns are returned.  **Note:** If no campaigns are specified, data for all running campaigns in the Application is returned.  | [Optional] |
| **achievementIds** | `Array<string>` | Filter by one or more Achievement IDs, separated by a comma.  **Note:** If no achievements are specified, data for all the achievements in the Application is returned.  | [Optional] |
| **achievementStatus** | `active`, `scheduled` | Filter by the status of the achievement:  - &#x60;active&#x60;: Currently open for participation (&#x60;fixedStartDate&#x60; is not   set or in the past, and &#x60;endDate&#x60; is not set or in the future). - &#x60;scheduled&#x60;: Starts in the future (&#x60;fixedStartDate&#x60; is in the future).  **Note:** If not specified, only &#x60;active&#x60; achievements are returned.  | [Optional] [Enum: active, scheduled] |
| **currentProgressStatus** | `inprogress`, `completed`, `not_started` | Filter by the customer\&#39;s current progress status in the achievement:  - &#x60;inprogress&#x60;: The customer has started the achievement in the current   period and has not yet reached the &#x60;target&#x60;. - &#x60;completed&#x60;: The customer has reached the &#x60;target&#x60; in the current   period. - &#x60;not_started&#x60;: The customer has not started the achievement yet, or   the previous period of a recurring achievement has ended and they have   not made progress in the new period yet.  | [Optional] [Enum: inprogress, completed, not_started] |
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `1000`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |

### Return type

[**GetCustomerAchievements200Response**](GetCustomerAchievements200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCustomerInventory

> CustomerInventory getCustomerInventory(integrationId, profile, referrals, coupons, loyalty, giveaways, achievements, unlockedRewards)

List customer data

Return a snapshot of the customer profile including the entities referencing this customer profile\&#39;s &#x60;integrationId&#x60;. Typical entities returned are: customer profile information, referral codes, loyalty points, loyalty cards, reserved coupons and achievements.   &gt; [!note] Reserved coupons also include redeemed coupons.  When &#x60;achievements&#x3D;true&#x60;, the &#x60;achievements&#x60; array contains the customer\&#39;s progress  in the achievements they have participated in. Only achievements the customer  has started are returned, whether they are in progress, completed, or expired.   Recurring achievements can appear more than once, once per iteration. The  achievements cannot be filtered or paginated.  &gt; [!note] To list all the achievements available to the customer, including the ones &gt; they have not started, and to filter or paginate the results, use the [List customer\&#39;s available achievements](https://docs.talon.one/integration-api#tag/Achievements/operation/getCustomerAchievements) &gt; endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetCustomerInventoryRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\'s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 
    integrationId: integrationId_example,
    // boolean | Set to `true` to include customer profile information in the response. (optional)
    profile: true,
    // boolean | Set to `true` to include referral information in the response. (optional)
    referrals: true,
    // boolean | Set to `true` to include coupon information in the response. (optional)
    coupons: true,
    // boolean | Set to `true` to include loyalty information in the response. (optional)
    loyalty: true,
    // boolean | Set to `true` to include giveaways information in the response. (optional)
    giveaways: true,
    // boolean | Set to `true` to include the customer\'s progress in achievements in the  response. Only achievements the customer has started are returned, whether  they are in progress, completed, or expired.  Recurring achievements can appear more than once, once per iteration. The  achievements cannot be filtered or paginated.  (optional)
    achievements: true,
    // boolean | The instances of this reward that the customer has unlocked but not used. Expired customer rewards are not returned. (optional)
    unlockedRewards: true,
  } satisfies GetCustomerInventoryRequest;

  try {
    const data = await api.getCustomerInventory(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationId** | `string` | The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | [Defaults to `undefined`] |
| **profile** | `boolean` | Set to &#x60;true&#x60; to include customer profile information in the response. | [Optional] [Defaults to `undefined`] |
| **referrals** | `boolean` | Set to &#x60;true&#x60; to include referral information in the response. | [Optional] [Defaults to `undefined`] |
| **coupons** | `boolean` | Set to &#x60;true&#x60; to include coupon information in the response. | [Optional] [Defaults to `undefined`] |
| **loyalty** | `boolean` | Set to &#x60;true&#x60; to include loyalty information in the response. | [Optional] [Defaults to `undefined`] |
| **giveaways** | `boolean` | Set to &#x60;true&#x60; to include giveaways information in the response. | [Optional] [Defaults to `undefined`] |
| **achievements** | `boolean` | Set to &#x60;true&#x60; to include the customer\&#39;s progress in achievements in the  response. Only achievements the customer has started are returned, whether  they are in progress, completed, or expired.  Recurring achievements can appear more than once, once per iteration. The  achievements cannot be filtered or paginated.  | [Optional] [Defaults to `undefined`] |
| **unlockedRewards** | `boolean` | The instances of this reward that the customer has unlocked but not used. Expired customer rewards are not returned. | [Optional] [Defaults to `undefined`] |

### Return type

[**CustomerInventory**](CustomerInventory.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCustomerRewards

> GetCustomerRewards200Response getCustomerRewards(integrationId, status, pageSize, skip, withTotalResultSize)

List customer\&#39;s rewards

List the rewards held by a given customer profile. This includes shared rewards unlocked with a loyalty card linked to the customer. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetCustomerRewardsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The integration identifier for this customer profile. Must be:  - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID. 
    integrationId: integrationId_example,
    // Array<'unlocked' | 'used' | 'expired'> | Filter results by one or more customer reward statuses.  **Note:** If no status is specified, rewards of all statuses are returned.  (optional)
    status: ...,
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
    // boolean | When this flag is set, the result includes the total number of results for this query. This might decrease performance on large data sets.   - When `true`: `totalResultSize` contains the total number of results for this query.  - When `false`: Only `hasMore` is returned, and it is set to `true` when there are more results than shown on the page.  (optional)
    withTotalResultSize: true,
  } satisfies GetCustomerRewardsRequest;

  try {
    const data = await api.getCustomerRewards(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationId** | `string` | The integration identifier for this customer profile. Must be:  - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  | [Defaults to `undefined`] |
| **status** | `unlocked`, `used`, `expired` | Filter results by one or more customer reward statuses.  **Note:** If no status is specified, rewards of all statuses are returned.  | [Optional] [Enum: unlocked, used, expired] |
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `1000`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |
| **withTotalResultSize** | `boolean` | When this flag is set, the result includes the total number of results for this query. This might decrease performance on large data sets.   - When &#x60;true&#x60;: &#x60;totalResultSize&#x60; contains the total number of results for this query.  - When &#x60;false&#x60;: Only &#x60;hasMore&#x60; is returned, and it is set to &#x60;true&#x60; when there are more results than shown on the page.  | [Optional] [Defaults to `undefined`] |

### Return type

[**GetCustomerRewards200Response**](GetCustomerRewards200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getCustomerSession

> IntegrationCustomerSessionResponse getCustomerSession(customerSessionId)

Get customer session

Get the details of the given customer session.  You can get the same data via other endpoints that also apply changes, which can help you save requests and increase performance. See:  - [Update customer session](#tag/Customer-sessions/operation/updateCustomerSessionV2) - [Update customer profile](#tag/Customer-profiles/operation/updateCustomerProfileV2) 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetCustomerSessionRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\'s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with `%20`. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp). 
    customerSessionId: customerSessionId_example,
  } satisfies GetCustomerSessionRequest;

  try {
    const data = await api.getCustomerSession(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **customerSessionId** | `string` | The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with &#x60;%20&#x60;. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp).  | [Defaults to `undefined`] |

### Return type

[**IntegrationCustomerSessionResponse**](IntegrationCustomerSessionResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getEventV3

> EventV3 getEventV3(integrationId)

Get advanced event

Retrieve an advanced event by its identifier. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetEventV3Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The unique ID of the advanced event.
    integrationId: integrationId_example,
  } satisfies GetEventV3Request;

  try {
    const data = await api.getEventV3(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationId** | `string` | The unique ID of the advanced event. | [Defaults to `undefined`] |

### Return type

[**EventV3**](EventV3.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLoyaltyBalances

> LoyaltyBalancesWithTiers getLoyaltyBalances(loyaltyProgramId, integrationId, endDate, subledgerId, includeTiers, includeProjectedTier)

Get customer\&#39;s loyalty balances

Retrieve loyalty ledger balances for the given Integration ID in the specified loyalty program.  You can filter balances by date and subledger ID, and include tier-related information in the response.  &gt; [!note] If no filtering options are applied, you retrieve all loyalty &gt; balances on the current date for the given integration ID.  Loyalty balances are calculated when Talon.One receives your request using the points stored in our database, so retrieving a large number of balances at once can impact performance.  For more information, see: - [Managing card-based loyalty program data](https://docs.talon.one/docs/product/loyalty-programs/card-based/managing-loyalty-cards) - [Managing profile-based loyalty program data](https://docs.talon.one/docs/product/loyalty-programs/profile-based/managing-pb-lp-data) 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetLoyaltyBalancesRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    integrationId: integrationId_example,
    // Date | Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  > [!note] **Spent points and `endDate`**<br> > The `spentPoints` property is calculated differently depending on whether you set `endDate`: > - Without `endDate`, `spentPoints` is a net value: the points deducted minus the points >   reimbursed, for example, when a closed customer session is reopened. This matches >   the spent points shown in the Campaign Manager. > - With `endDate`, `spentPoints` is a gross value: all points deducted up to `endDate`, >   without subtracting reimbursements. This applies even when `endDate` is close to >   the current time. > > For example, a customer redeems 75 points in a customer session. The session is closed, > reopened, and closed again, so the ledger contains two deductions of 75 points and one > reimbursement of 75 points. Without `endDate`, `spentPoints` is `75`. With `endDate` set > to a time after these events, for example, `2024-05-31T00:00:00Z`, `spentPoints` is `150`.  (optional)
    endDate: 2013-10-20T19:20:30+01:00,
    // string | The ID of the subledger by which we filter the data. (optional)
    subledgerId: subledgerId_example,
    // boolean | Indicates whether tier information is included in the response.  When set to `true`, the response includes information about the current tier and the number of points required to move to next tier.  Cannot be combined with `endDate`.  (optional)
    includeTiers: true,
    // boolean | Indicates whether the customer\'s projected tier information is included in the response.  When set to `true`, the response includes information about the customer\'s active points and the name of the projected tier.  Cannot be combined with `endDate`.  **Note** We recommend filtering by `subledgerId` for better performance.  (optional)
    includeProjectedTier: true,
  } satisfies GetLoyaltyBalancesRequest;

  try {
    const data = await api.getLoyaltyBalances(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **integrationId** | `string` | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | [Defaults to `undefined`] |
| **endDate** | `Date` | Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  &gt; [!note] **Spent points and &#x60;endDate&#x60;**&lt;br&gt; &gt; The &#x60;spentPoints&#x60; property is calculated differently depending on whether you set &#x60;endDate&#x60;: &gt; - Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a net value: the points deducted minus the points &gt;   reimbursed, for example, when a closed customer session is reopened. This matches &gt;   the spent points shown in the Campaign Manager. &gt; - With &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a gross value: all points deducted up to &#x60;endDate&#x60;, &gt;   without subtracting reimbursements. This applies even when &#x60;endDate&#x60; is close to &gt;   the current time. &gt; &gt; For example, a customer redeems 75 points in a customer session. The session is closed, &gt; reopened, and closed again, so the ledger contains two deductions of 75 points and one &gt; reimbursement of 75 points. Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is &#x60;75&#x60;. With &#x60;endDate&#x60; set &gt; to a time after these events, for example, &#x60;2024-05-31T00:00:00Z&#x60;, &#x60;spentPoints&#x60; is &#x60;150&#x60;.  | [Optional] [Defaults to `undefined`] |
| **subledgerId** | `string` | The ID of the subledger by which we filter the data. | [Optional] [Defaults to `undefined`] |
| **includeTiers** | `boolean` | Indicates whether tier information is included in the response.  When set to &#x60;true&#x60;, the response includes information about the current tier and the number of points required to move to next tier.  Cannot be combined with &#x60;endDate&#x60;.  | [Optional] [Defaults to `false`] |
| **includeProjectedTier** | `boolean` | Indicates whether the customer\&#39;s projected tier information is included in the response.  When set to &#x60;true&#x60;, the response includes information about the customer\&#39;s active points and the name of the projected tier.  Cannot be combined with &#x60;endDate&#x60;.  **Note** We recommend filtering by &#x60;subledgerId&#x60; for better performance.  | [Optional] [Defaults to `false`] |

### Return type

[**LoyaltyBalancesWithTiers**](LoyaltyBalancesWithTiers.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLoyaltyCardBalances

> LoyaltyCardBalances getLoyaltyCardBalances(loyaltyProgramId, loyaltyCardId, endDate, subledgerId)

Get card\&#39;s point balances

Retrieve loyalty balances for the given loyalty card in the specified loyalty program with filtering options applied. If no filtering options are applied, all loyalty balances for the given loyalty card are returned. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetLoyaltyCardBalancesRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyaltyCardId: loyaltyCardId_example,
    // Date | Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  > [!note] **Spent points and `endDate`**<br> > `spentPoints` is calculated differently depending on whether you set `endDate`: > - Without `endDate`, `spentPoints` is a net value: the points deducted minus the points >   reimbursed, for example, when a closed customer session is reopened. This matches >   the spent points shown in the Campaign Manager. > - With `endDate`, `spentPoints` is a gross value: all points deducted up to `endDate`, >   without subtracting reimbursements. This applies even when `endDate` is close to >   the current time. > > For example, a customer redeems 75 points in a customer session. The session is closed, > reopened, and closed again, so the ledger contains two deductions of 75 points and one > reimbursement of 75 points. Without `endDate`, `spentPoints` is `75`. With `endDate` set > to a time after these events, for example, `2024-05-31T00:00:00Z`, `spentPoints` is `150`.  (optional)
    endDate: 2013-10-20T19:20:30+01:00,
    // Array<string> | Filter results by one or more subledger IDs. Must be exact match. (optional)
    subledgerId: ...,
  } satisfies GetLoyaltyCardBalancesRequest;

  try {
    const data = await api.getLoyaltyCardBalances(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **loyaltyCardId** | `string` | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | [Defaults to `undefined`] |
| **endDate** | `Date` | Used to return expired, active, and pending loyalty balances before this timestamp. You can enter any past, present, or future timestamp value.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  &gt; [!note] **Spent points and &#x60;endDate&#x60;**&lt;br&gt; &gt; &#x60;spentPoints&#x60; is calculated differently depending on whether you set &#x60;endDate&#x60;: &gt; - Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a net value: the points deducted minus the points &gt;   reimbursed, for example, when a closed customer session is reopened. This matches &gt;   the spent points shown in the Campaign Manager. &gt; - With &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is a gross value: all points deducted up to &#x60;endDate&#x60;, &gt;   without subtracting reimbursements. This applies even when &#x60;endDate&#x60; is close to &gt;   the current time. &gt; &gt; For example, a customer redeems 75 points in a customer session. The session is closed, &gt; reopened, and closed again, so the ledger contains two deductions of 75 points and one &gt; reimbursement of 75 points. Without &#x60;endDate&#x60;, &#x60;spentPoints&#x60; is &#x60;75&#x60;. With &#x60;endDate&#x60; set &gt; to a time after these events, for example, &#x60;2024-05-31T00:00:00Z&#x60;, &#x60;spentPoints&#x60; is &#x60;150&#x60;.  | [Optional] [Defaults to `undefined`] |
| **subledgerId** | `Array<string>` | Filter results by one or more subledger IDs. Must be exact match. | [Optional] |

### Return type

[**LoyaltyCardBalances**](LoyaltyCardBalances.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLoyaltyCardPoints

> GetLoyaltyCardPoints200Response getLoyaltyCardPoints(loyaltyProgramId, loyaltyCardId, status, subledgerId, customerSessionIDs, transactionUUIDs, pageSize, skip, sort)

List card\&#39;s unused loyalty points

Get paginated results of loyalty points for a given loyalty card identifier in a card-based loyalty program. This endpoint returns only the balances of unused points on a loyalty card.  You can filter points by status: - &#x60;active&#x60;: Points ready to be redeemed. - &#x60;pending&#x60;: Points with a start date in the future. - &#x60;expired&#x60;: Points with an expiration date in the past. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetLoyaltyCardPointsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyaltyCardId: loyaltyCardId_example,
    // 'active' | 'pending' | 'expired' | Filter points based on their status. (optional)
    status: status_example,
    // Array<string> | Filter results by one or more subledger IDs. Must be exact match. (optional)
    subledgerId: ...,
    // Array<string> | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    customerSessionIDs: ...,
    // Array<string> | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    transactionUUIDs: ...,
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
    // 'startDate' | 'expiryDate' | The field by which results should be sorted. You can enter one of the following values:  - `startDate`: Sorts the results by the start date of the points. - `expiryDate`: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with `-`.  **Note:** You can only sort by one field at a time.  (optional)
    sort: sort_example,
  } satisfies GetLoyaltyCardPointsRequest;

  try {
    const data = await api.getLoyaltyCardPoints(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **loyaltyCardId** | `string` | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | [Defaults to `undefined`] |
| **status** | `active`, `pending`, `expired` | Filter points based on their status. | [Optional] [Defaults to `&#39;active&#39;`] [Enum: active, pending, expired] |
| **subledgerId** | `Array<string>` | Filter results by one or more subledger IDs. Must be exact match. | [Optional] |
| **customerSessionIDs** | `Array<string>` | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [Optional] |
| **transactionUUIDs** | `Array<string>` | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [Optional] |
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `50`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |
| **sort** | `startDate`, `expiryDate` | The field by which results should be sorted. You can enter one of the following values:  - &#x60;startDate&#x60;: Sorts the results by the start date of the points. - &#x60;expiryDate&#x60;: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with &#x60;-&#x60;.  **Note:** You can only sort by one field at a time.  | [Optional] [Defaults to `undefined`] [Enum: startDate, expiryDate] |

### Return type

[**GetLoyaltyCardPoints200Response**](GetLoyaltyCardPoints200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLoyaltyCardTransactions

> GetLoyaltyCardTransactions200Response getLoyaltyCardTransactions(loyaltyProgramId, loyaltyCardId, subledgerId, loyaltyTransactionType, startDate, endDate, customerSessionIDs, transactionUUIDs, pageSize, skip, awaitsActivation)

List card\&#39;s transactions

Retrieve loyalty transaction logs for the given loyalty card in the specified loyalty program with filtering options applied. If no filtering options are applied, the last 50 loyalty transactions for the given loyalty card are returned. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetLoyaltyCardTransactionsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyaltyCardId: loyaltyCardId_example,
    // Array<string> | Filter results by one or more subledger IDs. Must be exact match. (optional)
    subledgerId: ...,
    // 'manual' | 'session' | 'import' | Filter results by loyalty transaction type: - `manual`: Loyalty transaction that was done manually. - `session`: Loyalty transaction that resulted from a customer session. - `import`: Loyalty transaction that was imported from a CSV file.  (optional)
    loyaltyTransactionType: loyaltyTransactionType_example,
    // Date | Date and time from which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    startDate: 2013-10-20T19:20:30+01:00,
    // Date | Date and time by which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    endDate: 2013-10-20T19:20:30+01:00,
    // Array<string> | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    customerSessionIDs: ...,
    // Array<string> | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    transactionUUIDs: ...,
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
    // boolean | If `true`: Filters results to include only point transactions that have action-based activation and have not expired.  If `false`: Returns a `400` response.  (optional)
    awaitsActivation: true,
  } satisfies GetLoyaltyCardTransactionsRequest;

  try {
    const data = await api.getLoyaltyCardTransactions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **loyaltyCardId** | `string` | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | [Defaults to `undefined`] |
| **subledgerId** | `Array<string>` | Filter results by one or more subledger IDs. Must be exact match. | [Optional] |
| **loyaltyTransactionType** | `manual`, `session`, `import` | Filter results by loyalty transaction type: - &#x60;manual&#x60;: Loyalty transaction that was done manually. - &#x60;session&#x60;: Loyalty transaction that resulted from a customer session. - &#x60;import&#x60;: Loyalty transaction that was imported from a CSV file.  | [Optional] [Defaults to `undefined`] [Enum: manual, session, import] |
| **startDate** | `Date` | Date and time from which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **endDate** | `Date` | Date and time by which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **customerSessionIDs** | `Array<string>` | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [Optional] |
| **transactionUUIDs** | `Array<string>` | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [Optional] |
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `50`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |
| **awaitsActivation** | `boolean` | If &#x60;true&#x60;: Filters results to include only point transactions that have action-based activation and have not expired.  If &#x60;false&#x60;: Returns a &#x60;400&#x60; response.  | [Optional] [Defaults to `undefined`] |

### Return type

[**GetLoyaltyCardTransactions200Response**](GetLoyaltyCardTransactions200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLoyaltyProgramProfilePoints

> GetLoyaltyProgramProfilePoints200Response getLoyaltyProgramProfilePoints(loyaltyProgramId, integrationId, status, subledgerId, customerSessionIDs, transactionUUIDs, pageSize, skip, sort)

List customer\&#39;s unused loyalty points

Get paginated results of loyalty points for a given Integration ID in the specified profile-based loyalty program. This endpoint returns only the balances of unused points linked to a customer profile.  You can filter points by status: - &#x60;active&#x60;: Points ready to be redeemed. - &#x60;pending&#x60;: Points with a start date in the future. - &#x60;expired&#x60;: Points with an expiration date in the past. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetLoyaltyProgramProfilePointsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    integrationId: integrationId_example,
    // 'active' | 'pending' | 'expired' | Filter points based on their status. (optional)
    status: status_example,
    // Array<string> | Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?subledgerId=id1&subledgerId=id2`.  The response contains only data associated with the specified subledgers.  (optional)
    subledgerId: ...,
    // Array<string> | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    customerSessionIDs: ...,
    // Array<string> | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    transactionUUIDs: ...,
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
    // 'startDate' | 'expiryDate' | The field by which results should be sorted. You can enter one of the following values:  - `startDate`: Sorts the results by the start date of the points. - `expiryDate`: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with `-`.  **Note:** You can only sort by one field at a time.  (optional)
    sort: sort_example,
  } satisfies GetLoyaltyProgramProfilePointsRequest;

  try {
    const data = await api.getLoyaltyProgramProfilePoints(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **integrationId** | `string` | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | [Defaults to `undefined`] |
| **status** | `active`, `pending`, `expired` | Filter points based on their status. | [Optional] [Defaults to `&#39;active&#39;`] [Enum: active, pending, expired] |
| **subledgerId** | `Array<string>` | Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?subledgerId&#x3D;id1&amp;subledgerId&#x3D;id2&#x60;.  The response contains only data associated with the specified subledgers.  | [Optional] |
| **customerSessionIDs** | `Array<string>` | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [Optional] |
| **transactionUUIDs** | `Array<string>` | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [Optional] |
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `50`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |
| **sort** | `startDate`, `expiryDate` | The field by which results should be sorted. You can enter one of the following values:  - &#x60;startDate&#x60;: Sorts the results by the start date of the points. - &#x60;expiryDate&#x60;: Sorts the results by the expiry date of the points.  By default, results are sorted in ascending order. To sort them in descending order, prefix the field name with &#x60;-&#x60;.  **Note:** You can only sort by one field at a time.  | [Optional] [Defaults to `undefined`] [Enum: startDate, expiryDate] |

### Return type

[**GetLoyaltyProgramProfilePoints200Response**](GetLoyaltyProgramProfilePoints200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getLoyaltyProgramProfileTransactions

> GetLoyaltyProgramProfileTransactions200Response getLoyaltyProgramProfileTransactions(loyaltyProgramId, integrationId, customerSessionIDs, transactionUUIDs, subledgerId, loyaltyTransactionType, startDate, endDate, pageSize, skip, awaitsActivation)

List customer\&#39;s loyalty transactions

Retrieve paginated results of loyalty transaction logs for the given Integration ID in the specified loyalty program.  You can filter transactions by date. If no filters are applied, the last 50 loyalty transactions for the given integration ID are returned.  &gt; [!note] To retrieve all loyalty program transaction logs in a given &gt; loyalty program, use the [List loyalty program transactions](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyProgramTransactions) &gt; endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetLoyaltyProgramProfileTransactionsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier. 
    integrationId: integrationId_example,
    // Array<string> | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?customerSessionIDs=id1&customerSessionIDs=id2`.  The response contains only data associated with the specified sessions.  (optional)
    customerSessionIDs: ...,
    // Array<string> | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, `?transactionUUIDs=uuid1&transactionUUIDs=uuid2`.  The response contains only data associated with the specified transactions.  (optional)
    transactionUUIDs: ...,
    // Array<string> | Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, `?subledgerId=id1&subledgerId=id2`.  The response contains only data associated with the specified subledgers.  (optional)
    subledgerId: ...,
    // 'manual' | 'session' | 'import' | Filter results by loyalty transaction type: - `manual`: Loyalty transaction that was done manually. - `session`: Loyalty transaction that resulted from a customer session. - `import`: Loyalty transaction that was imported from a CSV file.  (optional)
    loyaltyTransactionType: loyaltyTransactionType_example,
    // Date | Date and time from which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    startDate: 2013-10-20T19:20:30+01:00,
    // Date | Date and time by which results are returned. Results are filtered by transaction creation date.  > [!note] **Note** > - This must be an RFC3339 timestamp string. > - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting >   considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    endDate: 2013-10-20T19:20:30+01:00,
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
    // boolean | If `true`: Filters results to include only point transactions that have action-based activation and have not expired.  If `false`: Returns a `400` response.  (optional)
    awaitsActivation: true,
  } satisfies GetLoyaltyProgramProfileTransactionsRequest;

  try {
    const data = await api.getLoyaltyProgramProfileTransactions(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **integrationId** | `string` | The integration identifier for this customer profile. Must be: - Unique within the deployment. - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  Once set, you cannot update this identifier.  | [Defaults to `undefined`] |
| **customerSessionIDs** | `Array<string>` | Filter the results by a list of customer session IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?customerSessionIDs&#x3D;id1&amp;customerSessionIDs&#x3D;id2&#x60;.  The response contains only data associated with the specified sessions.  | [Optional] |
| **transactionUUIDs** | `Array<string>` | Filter the results by a list of transaction UUIDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?transactionUUIDs&#x3D;uuid1&amp;transactionUUIDs&#x3D;uuid2&#x60;.  The response contains only data associated with the specified transactions.  | [Optional] |
| **subledgerId** | `Array<string>` | Filter the results by a list of subledger IDs.  To include multiple IDs, repeat the parameter for each one, for example, &#x60;?subledgerId&#x3D;id1&amp;subledgerId&#x3D;id2&#x60;.  The response contains only data associated with the specified subledgers.  | [Optional] |
| **loyaltyTransactionType** | `manual`, `session`, `import` | Filter results by loyalty transaction type: - &#x60;manual&#x60;: Loyalty transaction that was done manually. - &#x60;session&#x60;: Loyalty transaction that resulted from a customer session. - &#x60;import&#x60;: Loyalty transaction that was imported from a CSV file.  | [Optional] [Defaults to `undefined`] [Enum: manual, session, import] |
| **startDate** | `Date` | Date and time from which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **endDate** | `Date` | Date and time by which results are returned. Results are filtered by transaction creation date.  &gt; [!note] **Note** &gt; - This must be an RFC3339 timestamp string. &gt; - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting &gt;   considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `50`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |
| **awaitsActivation** | `boolean` | If &#x60;true&#x60;: Filters results to include only point transactions that have action-based activation and have not expired.  If &#x60;false&#x60;: Returns a &#x60;400&#x60; response.  | [Optional] [Defaults to `undefined`] |

### Return type

[**GetLoyaltyProgramProfileTransactions200Response**](GetLoyaltyProgramProfileTransactions200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## getReservedCustomers

> GetReservedCustomers200Response getReservedCustomers(couponValue)

List customers that have this coupon reserved

Return all customers that have this coupon marked as reserved. This includes hard and soft reservations. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { GetReservedCustomersRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `SUMMER25%OFF` as `SUMMER25%25OFF`. 
    couponValue: couponValue_example,
  } satisfies GetReservedCustomersRequest;

  try {
    const data = await api.getReservedCustomers(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **couponValue** | `string` | The code of the coupon.  **Important:** The coupon code requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;SUMMER25%OFF&#x60; as &#x60;SUMMER25%25OFF&#x60;.  | [Defaults to `undefined`] |

### Return type

[**GetReservedCustomers200Response**](GetReservedCustomers200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationGetAllCampaigns

> IntegrationGetAllCampaigns200Response integrationGetAllCampaigns(pageSize, skip, campaignIds, startAfter, startBefore, endAfter, endBefore, storeId, audienceId)

List all running campaigns

Retrieve all running campaigns for the specified Application. You can filter the results by providing specific campaign IDs or a range of  start and end dates. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { IntegrationGetAllCampaignsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
    // Array<string> | Filter by one or more campaign IDs, separated by a comma.  **Note:** If no campaigns are specified, data for all the campaigns in the Application is returned.  (optional)
    campaignIds: ...,
    // Date | Filter results to only include campaigns that start on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    startAfter: 2013-10-20T19:20:30+01:00,
    // Date | Filter results to only include campaigns that start on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    startBefore: 2013-10-20T19:20:30+01:00,
    // Date | Filter results to only include campaigns that end on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    endAfter: 2013-10-20T19:20:30+01:00,
    // Date | Filter results to only include campaigns that end on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, `T23:59:59` to specify the end of the day. The time zone setting considered is `UTC`. If you do not include a time component, a default time value of `T00:00:00` (midnight) in `UTC` is considered.  (optional)
    endBefore: 2013-10-20T19:20:30+01:00,
    // number | Filter results to campaigns linked to the specified store ID. (optional)
    storeId: 789,
    // number | Filter results to campaigns linked to the specified audience ID. (optional)
    audienceId: 789,
  } satisfies IntegrationGetAllCampaignsRequest;

  try {
    const data = await api.integrationGetAllCampaigns(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `50`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |
| **campaignIds** | `Array<string>` | Filter by one or more campaign IDs, separated by a comma.  **Note:** If no campaigns are specified, data for all the campaigns in the Application is returned.  | [Optional] |
| **startAfter** | `Date` | Filter results to only include campaigns that start on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **startBefore** | `Date` | Filter results to only include campaigns that start on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **endAfter** | `Date` | Filter results to only include campaigns that end on or after  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **endBefore** | `Date` | Filter results to only include campaigns that end on or before  the specified timestamp.  **Note:**  - It must be an RFC3339 timestamp string.  - You can include a time component in your string, for example, &#x60;T23:59:59&#x60; to specify the end of the day. The time zone setting considered is &#x60;UTC&#x60;. If you do not include a time component, a default time value of &#x60;T00:00:00&#x60; (midnight) in &#x60;UTC&#x60; is considered.  | [Optional] [Defaults to `undefined`] |
| **storeId** | `number` | Filter results to campaigns linked to the specified store ID. | [Optional] [Defaults to `undefined`] |
| **audienceId** | `number` | Filter results to campaigns linked to the specified audience ID. | [Optional] [Defaults to `undefined`] |

### Return type

[**IntegrationGetAllCampaigns200Response**](IntegrationGetAllCampaigns200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationRewardsCatalog

> IntegrationRewardsCatalog200Response integrationRewardsCatalog(pageSize, skip, pointsFrom, pointsTo, includeFree, loyaltyProgramId, subledgerId, profileIntegrationId, loyaltyCardId)

List rewards in the catalog

Retrieve the rewards catalog for the Application. Returns a paginated list of rewards. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { IntegrationRewardsCatalogRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The number of items in the response. (optional)
    pageSize: 789,
    // number | The number of items to skip when paging through large result sets. (optional)
    skip: 789,
    // number | Return only rewards whose points required is greater than or equal to this value. (optional)
    pointsFrom: 8.14,
    // number | Return only rewards whose points required is less than or equal to this value. (optional)
    pointsTo: 8.14,
    // boolean | Whether to include rewards that have no `pointsRequired`. These rewards are treated as free and available to all customers.  (optional)
    includeFree: true,
    // number | Return only rewards available in this loyalty program.  (optional)
    loyaltyProgramId: 789,
    // string | Return only rewards available in this subledger. Must be combined with `loyaltyProgramId`. To specify the main ledger, provide an empty string (\"\").  (optional)
    subledgerId: subledgerId_example,
    // string | The integration ID of the customer profile whose loyalty balances to include in the response. Balances are returned only when `loyaltyProgramId` is also provided.  For a reward with `pointsRequired` configured for a card-based loyalty program, eligibility can be evaluated based on both `profileIntegrationId` and `loyaltyCardId`, if both are provided. The required points are then checked against the card\'s balance.  (optional)
    profileIntegrationId: profileIntegrationId_example,
    // string | The identifier of the loyalty card whose loyalty balances to include in the response. Balances are returned only when `loyaltyProgramId` is also provided.  For a reward with `pointsRequired` configured for a card-based loyalty program, eligibility can be evaluated based on both `profileIntegrationId` and `loyaltyCardId`, if both are provided. The card must also be linked to that customer profile. - If `loyaltyCardId` is not provided, the reward returns the `CARD_REQUIRED` failure code, because there is no card balance to compare `pointsRequired` against. - If `profileIntegrationId` is not provided, the reward returns the `PROFILE_REQUIRED` failure code, because its eligibility cannot be evaluated without a customer profile.  (optional)
    loyaltyCardId: loyaltyCardId_example,
  } satisfies IntegrationRewardsCatalogRequest;

  try {
    const data = await api.integrationRewardsCatalog(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **pageSize** | `number` | The number of items in the response. | [Optional] [Defaults to `1000`] |
| **skip** | `number` | The number of items to skip when paging through large result sets. | [Optional] [Defaults to `undefined`] |
| **pointsFrom** | `number` | Return only rewards whose points required is greater than or equal to this value. | [Optional] [Defaults to `undefined`] |
| **pointsTo** | `number` | Return only rewards whose points required is less than or equal to this value. | [Optional] [Defaults to `undefined`] |
| **includeFree** | `boolean` | Whether to include rewards that have no &#x60;pointsRequired&#x60;. These rewards are treated as free and available to all customers.  | [Optional] [Defaults to `true`] |
| **loyaltyProgramId** | `number` | Return only rewards available in this loyalty program.  | [Optional] [Defaults to `undefined`] |
| **subledgerId** | `string` | Return only rewards available in this subledger. Must be combined with &#x60;loyaltyProgramId&#x60;. To specify the main ledger, provide an empty string (\&quot;\&quot;).  | [Optional] [Defaults to `undefined`] |
| **profileIntegrationId** | `string` | The integration ID of the customer profile whose loyalty balances to include in the response. Balances are returned only when &#x60;loyaltyProgramId&#x60; is also provided.  For a reward with &#x60;pointsRequired&#x60; configured for a card-based loyalty program, eligibility can be evaluated based on both &#x60;profileIntegrationId&#x60; and &#x60;loyaltyCardId&#x60;, if both are provided. The required points are then checked against the card\&#39;s balance.  | [Optional] [Defaults to `undefined`] |
| **loyaltyCardId** | `string` | The identifier of the loyalty card whose loyalty balances to include in the response. Balances are returned only when &#x60;loyaltyProgramId&#x60; is also provided.  For a reward with &#x60;pointsRequired&#x60; configured for a card-based loyalty program, eligibility can be evaluated based on both &#x60;profileIntegrationId&#x60; and &#x60;loyaltyCardId&#x60;, if both are provided. The card must also be linked to that customer profile. - If &#x60;loyaltyCardId&#x60; is not provided, the reward returns the &#x60;CARD_REQUIRED&#x60; failure code, because there is no card balance to compare &#x60;pointsRequired&#x60; against. - If &#x60;profileIntegrationId&#x60; is not provided, the reward returns the &#x60;PROFILE_REQUIRED&#x60; failure code, because its eligibility cannot be evaluated without a customer profile.  | [Optional] [Defaults to `undefined`] |

### Return type

[**IntegrationRewardsCatalog200Response**](IntegrationRewardsCatalog200Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## integrationUpdateLoyaltyCard

> LoyaltyCard integrationUpdateLoyaltyCard(loyaltyProgramId, loyaltyCardId, updateLoyaltyCardRequest)

Update loyalty card

Updates the details of a specific loyalty card. Use this endpoint to modify the card\&#39;s status and custom attribute values.  You must provide at least one of the following parameters: -   &#x60;status&#x60; -  &#x60;attributes&#x60; 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { IntegrationUpdateLoyaltyCardRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyaltyCardId: loyaltyCardId_example,
    // UpdateLoyaltyCardRequest | body
    updateLoyaltyCardRequest: ...,
  } satisfies IntegrationUpdateLoyaltyCardRequest;

  try {
    const data = await api.integrationUpdateLoyaltyCard(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **loyaltyCardId** | `string` | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | [Defaults to `undefined`] |
| **updateLoyaltyCardRequest** | [UpdateLoyaltyCardRequest](UpdateLoyaltyCardRequest.md) | body | |

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## joinLoyaltyProgram

> joinLoyaltyProgram(loyaltyProgramId, integrationId)

Join customer profile to loyalty program

Join a customer profile to the specified loyalty program.  If the customer profile does not exist, it will be created first using the provided &#x60;integrationId&#x60;, then joined to the loyalty program.  &gt; [!note] This endpoint only works with profile-based loyalty programs.  **Behavior**: - If the loyalty program does not exist, the request fails. - If the customer profile is already joined to the loyalty program, the request fails. - If the customer profile does not exist, it is created and then joined to the loyalty program. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { JoinLoyaltyProgramRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | The integration ID of the customer profile. You can get the `integrationId` of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\'s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint. 
    integrationId: integrationId_example,
  } satisfies JoinLoyaltyProgramRequest;

  try {
    const data = await api.joinLoyaltyProgram(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the profile-based loyalty program. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **integrationId** | `string` | The integration ID of the customer profile. You can get the &#x60;integrationId&#x60; of a profile using: - A customer session integration ID with the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. - The Management API with the [List application\&#39;s customers](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationCustomers) endpoint.  | [Defaults to `undefined`] |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## linkLoyaltyCardToProfile

> LoyaltyCard linkLoyaltyCardToProfile(loyaltyProgramId, loyaltyCardId, loyaltyCardRegistration)

Link customer profile to card

[Loyalty cards](https://docs.talon.one/docs/product/loyalty-programs/card-based/card-based-overview) allow customers to collect and spend loyalty points within a [card-based loyalty program](https://docs.talon.one/docs/product/loyalty-programs/overview#loyalty-program-types).  They are useful to gamify loyalty programs and can be used with or without customer profiles linked to them.  Link a customer profile to a given loyalty card for the card to be set as **Registered**.  This affects how it can be used. See the [docs](https://docs.talon.one/docs/product/loyalty-programs/card-based/managing-loyalty-cards#linking-customer-profiles-to-a-loyalty-card).  &gt; [!note] You can link as many customer profiles to a given loyalty card as the &gt; [**card user limit**](https://docs.talon.one/docs/product/loyalty-programs/card-based/creating-cb-programs) &gt; allows. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { LinkLoyaltyCardToProfileRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyaltyCardId: loyaltyCardId_example,
    // LoyaltyCardRegistration | body
    loyaltyCardRegistration: ...,
  } satisfies LinkLoyaltyCardToProfileRequest;

  try {
    const data = await api.linkLoyaltyCardToProfile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | Identifier of the card-based loyalty program containing the loyalty card. You can get the ID with the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **loyaltyCardId** | `string` | Identifier of the loyalty card. You can get the identifier with the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | [Defaults to `undefined`] |
| **loyaltyCardRegistration** | [LoyaltyCardRegistration](LoyaltyCardRegistration.md) | body | |

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## reopenCustomerSession

> ReopenSessionResponse reopenCustomerSession(customerSessionId, idempotencyKey)

Reopen customer session

Reopen a closed [customer session](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions).  For example, if a session has been completed but still needs to be edited, you can reopen it with this endpoint.  A reopen session is treated like a standard open session.  When reopening a session:  - The &#x60;talon_session_reopened&#x60; event is triggered. You can see it in the **Events** view in the Campaign Manager. - The session state is updated to &#x60;open&#x60;. - Any modified budgets and triggered effects are rolled back when the session closes. - Depending on the [return policy](https://docs.talon.one/docs/product/loyalty-programs/managing-loyalty-programs#return-policy)  in your loyalty programs, points are rolled back in the following ways:   - Pending points are rolled back automatically.   - If **Active points deduction** setting is enabled, any points that were earned and activated when the session closed   are rolled back.   - If **Negative balance** is enabled, the rollback can create a negative points balance.  &lt;details&gt;   &lt;summary&gt;&lt;strong&gt;Effects and budgets unimpacted by a session reopening&lt;/strong&gt;&lt;/summary&gt;   &lt;div&gt;     &lt;p&gt;The following effects and budgets remain in the state they were in when the session closed:&lt;/p&gt;     &lt;ul&gt;       &lt;li&gt;Add free item effect&lt;/li&gt;       &lt;li&gt;Award giveaway&lt;/li&gt;       &lt;li&gt;Coupon and referral creation&lt;/li&gt;       &lt;li&gt;Coupon reservation&lt;/li&gt;       &lt;li&gt;Custom effect&lt;/li&gt;       &lt;li&gt;Update attribute value&lt;/li&gt;       &lt;li&gt;Update cart item attribute value&lt;/li&gt;     &lt;/ul&gt;   &lt;/div&gt; &lt;/details&gt;  To see an example of a rollback, see the [Cancelling a session with campaign budgets](https://docs.talon.one/docs/dev/tutorials/rolling-back-effects) tutorial.  &gt; [!note] If your order workflow requires you to create a new session &gt; instead of reopening a session, use the &gt; [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) &gt; endpoint to cancel a closed session and create a new one.  &gt; [!note] To make request processing idempotent for this endpoint, include the &#x60;Idempotency-Key&#x60; header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { ReopenCustomerSessionRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\'s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint. 
    customerSessionId: customerSessionId_example,
    // string | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies ReopenCustomerSessionRequest;

  try {
    const data = await api.reopenCustomerSession(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **customerSessionId** | `string` | The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  | [Defaults to `undefined`] |
| **idempotencyKey** | `string` | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [Optional] [Defaults to `undefined`] |

### Return type

[**ReopenSessionResponse**](ReopenSessionResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## returnCartItems

> IntegrationStateV2 returnCartItems(customerSessionId, returnIntegrationRequest, dry, runRuleEngine, idempotencyKey)

Return cart items

Create a new return request for the specified cart items.  This endpoint automatically changes the session state from &#x60;closed&#x60; to &#x60;partially_returned&#x60;.  &gt; [!note] This will roll back any effects associated with these cart items. &gt; For more information, see [our documentation on session &gt; states](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions#customer-session-states) &gt; and [this tutorial](https://docs.talon.one/docs/dev/tutorials/partially-returning-a-session).  &gt; [!note] To make request processing idempotent for this endpoint, include the &#x60;Idempotency-Key&#x60; header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { ReturnCartItemsRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\'s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint. 
    customerSessionId: customerSessionId_example,
    // ReturnIntegrationRequest | body
    returnIntegrationRequest: ...,
    // boolean | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  (optional)
    dry: true,
    // boolean | When set to `true`, reevaluates the updated session after items are returned. Only reevaluates campaigns where `reevaluateOnReturn` is set to `true` and which produced an effect when the session was closed.  (optional)
    runRuleEngine: true,
    // string | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies ReturnCartItemsRequest;

  try {
    const data = await api.returnCartItems(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **customerSessionId** | `string` | The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  | [Defaults to `undefined`] |
| **returnIntegrationRequest** | [ReturnIntegrationRequest](ReturnIntegrationRequest.md) | body | |
| **dry** | `boolean` | Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  | [Optional] [Defaults to `undefined`] |
| **runRuleEngine** | `boolean` | When set to &#x60;true&#x60;, reevaluates the updated session after items are returned. Only reevaluates campaigns where &#x60;reevaluateOnReturn&#x60; is set to &#x60;true&#x60; and which produced an effect when the session was closed.  | [Optional] [Defaults to `undefined`] |
| **idempotencyKey** | `string` | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [Optional] [Defaults to `undefined`] |

### Return type

[**IntegrationStateV2**](IntegrationStateV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## syncCatalog

> Catalog syncCatalog(catalogId, catalogSyncRequest)

Sync cart item catalog

Perform the following actions for a given cart item catalog:  - Add an item to the catalog. - Add multiple items to the catalog. - Update the attributes of an item in the catalog. - Update the attributes of multiple items in the catalog. - Remove an item from the catalog. - Remove multiple items from the catalog. - Add a [price adjustment](https://docs.talon.one/docs/dev/integration-guides/set-up-price-types#price-adjustments)   to an item in the catalog.  You can either add, update, or delete up to 1000 cart items in a single request. Each item synced to a catalog must have a unique &#x60;SKU&#x60;.  For examples of each action, see the request body.  &gt; [!important] You can perform only one type of action in a single sync request. Syncing items with duplicate &#x60;SKU&#x60; values in a single request returns an error message with a &#x60;400&#x60; status code.   For more information, see [Sync a cart item catalog best practices](https://docs.talon.one/docs/dev/integration-guides/sync-cic#best-practices) and [Managing cart item catalogs](https://docs.talon.one/docs/product/account/dev-tools/managing-cart-item-catalogs).  ### Filtering cart items  Use [cart item attributes](https://docs.talon.one/docs/product/account/dev-tools/managing-attributes) to filter items and select the ones you want to edit or delete when editing or deleting more than one item at a time.  The &#x60;filters&#x60; array contains an object with the following properties:  - &#x60;attr&#x60;: A [cart item attribute](https://docs.talon.one/docs/product/account/dev-tools/managing-attributes)   connected to the catalog. It is applied to all items in the catalog. - &#x60;op&#x60;: The filtering operator indicating the relationship between the value   of each cart item in the catalog and the value of the &#x60;value&#x60; property for the attribute selected   in &#x60;attr&#x60;.    The value of &#x60;op&#x60; can be one of the following:    - &#x60;EQ&#x60;: Equal to &#x60;value&#x60;   - &#x60;LT&#x60;: Less than &#x60;value&#x60;   - &#x60;LE&#x60;: Less than or equal to &#x60;value&#x60;   - &#x60;GT&#x60;: Greater than &#x60;value&#x60;   - &#x60;GE&#x60;: Greater than or equal to &#x60;value&#x60;   - &#x60;IN&#x60;: One of the comma-separated values that &#x60;value&#x60; is set to.    **Note:** &#x60;GE&#x60;, &#x60;LE&#x60;, &#x60;GT&#x60;, &#x60;LT&#x60; are for numeric values only. - &#x60;value&#x60;: The value of the attribute selected in &#x60;attr&#x60;. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { SyncCatalogRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The ID of the catalog. You can find the ID in the Campaign Manager in **Account** > **Tools** > **Cart item catalogs**.
    catalogId: 789,
    // CatalogSyncRequest | body
    catalogSyncRequest: {"actions":[{"type":"ADD","payload":{"sku":"SKU1241028","attributes":{"color":"Navy blue","type":"shoes"},"replaceIfExists":true,"price":100,"product":{"name":"sneakers"}}}]},
  } satisfies SyncCatalogRequest;

  try {
    const data = await api.syncCatalog(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **catalogId** | `number` | The ID of the catalog. You can find the ID in the Campaign Manager in **Account** &gt; **Tools** &gt; **Cart item catalogs**. | [Defaults to `undefined`] |
| **catalogSyncRequest** | [CatalogSyncRequest](CatalogSyncRequest.md) | body | |

### Return type

[**Catalog**](Catalog.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## trackEventV2

> IntegrationEventV2Response trackEventV2(integrationEventV2Request, silent, dry, forceCompleteEvaluation, idempotencyKey)

Track event

Trigger a [custom event](https://docs.talon.one/docs/dev/concepts/entities/events#custom-events).  To use this endpoint:  1. [Create](https://docs.talon.one/docs/dev/concepts/entities/events#create-an-event) an event in the Campaign Manager. 1. In a rule, add the **Check for event types** [condition](https://docs.talon.one/docs/dev/concepts/entities/events#use-an-event-in-a-rule) and select the event you created. 1. Trigger the event with this endpoint.  You can [list](https://docs.talon.one/docs/product/applications/display-events#list-events) the received events in the **Events** view of the Campaign Manager.  For example, you can use this endpoint to trigger an event when a customer shares a link to a product. See our [tutorial](https://docs.talon.one/docs/product/tutorials/referrals/incentivizing-product-link-sharing).  &gt; [!note] **Note** &gt; - &#x60;profileId&#x60; is required even though the schema does not specify it. &gt; - If the customer profile ID is new, a new profile is automatically created but the &#x60;customer_profile_created&#x60; [built-in event ](https://docs.talon.one/docs/dev/concepts/entities/events) is **not** triggered. &gt; - We recommend sending requests sequentially. See [Manage parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#manage-parallel-requests). &gt; - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archive-a-campaign) are not considered in rule evaluation.  &gt; [!note] To make request processing idempotent for this endpoint, include the &#x60;Idempotency-Key&#x60; header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { TrackEventV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // IntegrationEventV2Request | body
    integrationEventV2Request: {profileId=customer-123, type=newsletter_signup, attributes={SubscriptionType=weekly}, responseContent=[customerProfile, triggeredCampaigns]},
    // string | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional)
    silent: silent_example,
    // boolean | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  (optional)
    dry: true,
    // boolean | Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires `dry=true`.  (optional)
    forceCompleteEvaluation: true,
    // string | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies TrackEventV2Request;

  try {
    const data = await api.trackEventV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationEventV2Request** | [IntegrationEventV2Request](IntegrationEventV2Request.md) | body | |
| **silent** | `string` | Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [Optional] [Defaults to `&#39;yes&#39;`] |
| **dry** | `boolean` | Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  | [Optional] [Defaults to `undefined`] |
| **forceCompleteEvaluation** | `boolean` | Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires &#x60;dry&#x3D;true&#x60;.  | [Optional] [Defaults to `false`] |
| **idempotencyKey** | `string` | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [Optional] [Defaults to `undefined`] |

### Return type

[**IntegrationEventV2Response**](IntegrationEventV2Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **204** | No content |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **409** | Too many requests or limit reached - Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#manage-parallel-requests). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## trackEventV3

> IntegrationEventV3Response trackEventV3(integrationEventV3Request, silent, dry, forceCompleteEvaluation)

Track advanced event

Trigger an [advanced event](https://docs.talon.one/docs/dev/concepts/entities/events#advanced-events).  Advanced events are idempotent, uniquely identifiable events. They can also reference a previously closed session to add more context for rule evaluation.  To use this endpoint:  1. [Create](https://docs.talon.one/docs/dev/concepts/entities/events#create-an-event) an event in the Campaign Manager. 1. In a rule, add the **Check for event types** [condition](https://docs.talon.one/docs/dev/concepts/entities/events#use-an-event-in-a-rule) and select the event you created. 1. Trigger the event with this endpoint.  You can [list](https://docs.talon.one/docs/product/applications/display-events#list-events) the received events in the **Events** view of the Campaign Manager.  For example, you can use this endpoint to award loyalty points after an order is delivered. See our [tutorial](https://docs.talon.one/docs/dev/tutorials/award-loyalty-points-after-delivery).  &gt; [!note] **Note** &gt; - If the customer profile does not exist, it will be created. However, the &#x60;customer_profile_created&#x60; [built-in event](https://docs.talon.one/docs/dev/concepts/entities/events#built-in-events) is **not** triggered. &gt; - We recommend sending requests sequentially. See [Manage parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#manage-parallel-requests). &gt; - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archive-a-campaign) are not considered in rule evaluation. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { TrackEventV3Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // IntegrationEventV3Request | body
    integrationEventV3Request: ...,
    // string | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional)
    silent: silent_example,
    // boolean | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  (optional)
    dry: true,
    // boolean | Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires `dry=true`.  (optional)
    forceCompleteEvaluation: true,
  } satisfies TrackEventV3Request;

  try {
    const data = await api.trackEventV3(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationEventV3Request** | [IntegrationEventV3Request](IntegrationEventV3Request.md) | body | |
| **silent** | `string` | Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [Optional] [Defaults to `&#39;yes&#39;`] |
| **dry** | `boolean` | Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  | [Optional] [Defaults to `undefined`] |
| **forceCompleteEvaluation** | `boolean` | Forces evaluation for all matching campaigns regardless of the [campaign evaluation mode](https://docs.talon.one/docs/product/applications/managing-campaign-evaluation#setting-campaign-evaluation-mode). Requires &#x60;dry&#x3D;true&#x60;.  | [Optional] [Defaults to `false`] |

### Return type

[**IntegrationEventV3Response**](IntegrationEventV3Response.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **409** | An advanced event already exists, too many requests, or limit reached. Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#manage-parallel-requests). |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## unlinkLoyaltyCardFromProfile

> LoyaltyCard unlinkLoyaltyCardFromProfile(loyaltyProgramId, loyaltyCardId, loyaltyCardRegistration)

Unlink customer profile from a loyalty card

Unlink a customer profile from a [registered](https://docs.talon.one/docs/product/loyalty-programs/card-based/managing-loyalty-cards#linking-customer-profiles-to-a-loyalty-card) loyalty card.  To get the &#x60;integrationId&#x60; of a customer profile, you can use the [Update customer session](https://docs.talon.one/integration-api#tag/Customer-sessions/operation/updateCustomerSessionV2) endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UnlinkLoyaltyCardFromProfileRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The identifier of the card-based loyalty program containing the loyalty card. You can get this ID using the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint. 
    loyaltyProgramId: 789,
    // string | The identifier of the loyalty card. You can get this ID using the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode `NewCard2026%` as `NewCard2026%25`. 
    loyaltyCardId: loyaltyCardId_example,
    // LoyaltyCardRegistration | body
    loyaltyCardRegistration: ...,
  } satisfies UnlinkLoyaltyCardFromProfileRequest;

  try {
    const data = await api.unlinkLoyaltyCardFromProfile(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **loyaltyProgramId** | `number` | The identifier of the card-based loyalty program containing the loyalty card. You can get this ID using the [List loyalty programs](https://docs.talon.one/management-api#tag/Loyalty/operation/getLoyaltyPrograms) endpoint.  | [Defaults to `undefined`] |
| **loyaltyCardId** | `string` | The identifier of the loyalty card. You can get this ID using the [List loyalty cards](https://docs.talon.one/management-api#tag/Loyalty-cards/operation/getLoyaltyCards) endpoint.  **Important**: The loyalty card ID requires [URL encoding](https://www.w3schools.com/tags//ref_urlencode.asp) if it contains special characters. For example, you must encode &#x60;NewCard2026%&#x60; as &#x60;NewCard2026%25&#x60;.  | [Defaults to `undefined`] |
| **loyaltyCardRegistration** | [LoyaltyCardRegistration](LoyaltyCardRegistration.md) | body | |

### Return type

[**LoyaltyCard**](LoyaltyCard.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## unlockReward

> IntegrationUnlockRewardResponse unlockReward(rewardId, integrationUnlockRewardRequest, dry)

Unlock a reward

Unlock a reward for a customer. If the reward has &#x60;pointsRequired&#x60; configured, the corresponding loyalty points are deducted from the customer\&#39;s balance.  To unlock a reward with the points of a loyalty card, provide the card in &#x60;loyaltyCardId&#x60;. The points are then deducted from the card, and the unlocked reward belongs to the card, which makes it available to all customer profiles linked to that card. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UnlockRewardRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The ID of the reward. You can get the ID with the [List rewards](#tag/Rewards/operation/listRewards) endpoint.
    rewardId: 789,
    // IntegrationUnlockRewardRequest
    integrationUnlockRewardRequest: ...,
    // boolean | When set to `true`, the rule evaluation is performed but no changes are persisted. Use this to preview the outcome of an unlocking. (optional)
    dry: true,
  } satisfies UnlockRewardRequest;

  try {
    const data = await api.unlockReward(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **rewardId** | `number` | The ID of the reward. You can get the ID with the [List rewards](#tag/Rewards/operation/listRewards) endpoint. | [Defaults to `undefined`] |
| **integrationUnlockRewardRequest** | [IntegrationUnlockRewardRequest](IntegrationUnlockRewardRequest.md) |  | |
| **dry** | `boolean` | When set to &#x60;true&#x60;, the rule evaluation is performed but no changes are persisted. Use this to preview the outcome of an unlocking. | [Optional] [Defaults to `undefined`] |

### Return type

[**IntegrationUnlockRewardResponse**](IntegrationUnlockRewardResponse.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **403** | Forbidden |  -  |
| **404** | Not found |  -  |
| **409** | Conflict. A reward unlock with this integration ID already exists. |  -  |
| **422** | Unprocessable entity. The reward unlock was rejected by the Rule Engine, for example because the customer already unlocked this reward, the customer has insufficient points, or the reward\&#39;s eligibility conditions are not met.  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateAudienceCustomersAttributes

> updateAudienceCustomersAttributes(audienceId, body)

Update profile attributes for all customers in audience

Update the specified profile attributes to the provided values for all customers in the specified audience. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UpdateAudienceCustomersAttributesRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The ID of the audience.
    audienceId: 789,
    // object | body
    body: Object,
  } satisfies UpdateAudienceCustomersAttributesRequest;

  try {
    const data = await api.updateAudienceCustomersAttributes(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **audienceId** | `number` | The ID of the audience. | [Defaults to `undefined`] |
| **body** | `object` | body | |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateAudienceV2

> Audience updateAudienceV2(audienceId, updateAudience)

Update audience name

Update the name of the given audience created by a third-party integration. Sending a request to this endpoint does **not** trigger the Rule Engine.   To update the audience\&#39;s members, use the [Update customer profile](#tag/Customer-profiles/operation/updateCustomerProfileV2) endpoint. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UpdateAudienceV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // number | The ID of the audience.
    audienceId: 789,
    // UpdateAudience | body
    updateAudience: ...,
  } satisfies UpdateAudienceV2Request;

  try {
    const data = await api.updateAudienceV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **audienceId** | `number` | The ID of the audience. | [Defaults to `undefined`] |
| **updateAudience** | [UpdateAudience](UpdateAudience.md) | body | |

### Return type

[**Audience**](Audience.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateCustomerProfileAudiences

> updateCustomerProfileAudiences(customerProfileAudienceRequest)

Update multiple customer profiles\&#39; audiences

Add customer profiles to or remove them from an audience.  The endpoint supports 1000 audience actions (&#x60;add&#x60; or &#x60;remove&#x60;) per request.  &gt; [!note] You can also do this using the &gt; [Update audience](https://docs.talon.one/docs/product/rules/effects/using-effects#updating-an-audience) &gt; effect. 

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UpdateCustomerProfileAudiencesRequest } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // CustomerProfileAudienceRequest | body
    customerProfileAudienceRequest: ...,
  } satisfies UpdateCustomerProfileAudiencesRequest;

  try {
    const data = await api.updateCustomerProfileAudiences(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **customerProfileAudienceRequest** | [CustomerProfileAudienceRequest](CustomerProfileAudienceRequest.md) | body | |

### Return type

`void` (Empty response body)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **204** | No Content |  -  |
| **400** | Bad request |  -  |
| **401** | Unauthorized |  -  |
| **404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateCustomerProfileV2

> CustomerProfileIntegrationResponseV2 updateCustomerProfileV2(integrationId, customerProfileIntegrationRequestV2, runRuleEngine, dry, idempotencyKey)

Update customer profile

Update or create a [Customer Profile](https://docs.talon.one/docs/dev/concepts/entities/customer-profiles). This endpoint triggers the Rule Builder.  You can use this endpoint to: - Set attributes on the given customer profile. Ensure you create the attributes in the Campaign Manager, first. - Modify the audience the customer profile is a member of.  &gt; [!note] **Note** &gt; - Updating a customer profile returns a response with the requested integration state. &gt; - The [Has joined an audience](https://docs.talon.one/docs/product/rules/conditions/available-conditions#audience-conditions) and &gt;   [Has left an audience](https://docs.talon.one/docs/product/rules/conditions/available-conditions#audience-conditions) conditions &gt;   only trigger through this endpoint. &gt; - You can use the &#x60;responseContent&#x60; property to save yourself extra API calls. For example, you can get &gt;   the customer profile details directly without extra requests. &gt; - We recommend sending requests sequentially. &gt;   See [Managing parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#managing-parallel-requests). &gt; - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archiving-a-campaign) are not considered in rule evaluation when &#x60;runRuleEngine&#x60; is &#x60;true&#x60;.  &gt; [!note] To make request processing idempotent for this endpoint, include the &#x60;Idempotency-Key&#x60; header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UpdateCustomerProfileV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.   Once set, you cannot update this identifier.  **Note**: It must be URL-encoded. For example, replace spaces with `%20`. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp). 
    integrationId: integrationId_example,
    // CustomerProfileIntegrationRequestV2 | body
    customerProfileIntegrationRequestV2: {"attributes":{"Name":"Chris Taylor","Email":"chris.taylor@example.com","SignupDate":"2026-01-21T15:04:05+07:00","PaymentMethod":"Bank transfer"}},
    // boolean | Indicates whether to run the Rule Engine.  If `true`, the response includes: - The effects generated by the triggered campaigns are returned in the `effects` property. - The created coupons and referral objects.  If `false`: - The rules are not executed and the `effects` property is always empty. - The response time improves. - You cannot use `responseContent` in the body.  (optional)
    runRuleEngine: true,
    // boolean | (Only works when `runRuleEngine=true`) Indicates whether to persist the changes. Changes are ignored when `dry=true`.  When set to `true`, you can use the `evaluableCampaignIds` body property to select specific campaigns to run.  (optional)
    dry: true,
    // string | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies UpdateCustomerProfileV2Request;

  try {
    const data = await api.updateCustomerProfileV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **integrationId** | `string` | The integration identifier for this customer profile. Must be:  - Unique within the deployment.  - Stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.   Once set, you cannot update this identifier.  **Note**: It must be URL-encoded. For example, replace spaces with &#x60;%20&#x60;. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp).  | [Defaults to `undefined`] |
| **customerProfileIntegrationRequestV2** | [CustomerProfileIntegrationRequestV2](CustomerProfileIntegrationRequestV2.md) | body | |
| **runRuleEngine** | `boolean` | Indicates whether to run the Rule Engine.  If &#x60;true&#x60;, the response includes: - The effects generated by the triggered campaigns are returned in the &#x60;effects&#x60; property. - The created coupons and referral objects.  If &#x60;false&#x60;: - The rules are not executed and the &#x60;effects&#x60; property is always empty. - The response time improves. - You cannot use &#x60;responseContent&#x60; in the body.  | [Optional] [Defaults to `false`] |
| **dry** | `boolean` | (Only works when &#x60;runRuleEngine&#x3D;true&#x60;) Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  When set to &#x60;true&#x60;, you can use the &#x60;evaluableCampaignIds&#x60; body property to select specific campaigns to run.  | [Optional] [Defaults to `undefined`] |
| **idempotencyKey** | `string` | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [Optional] [Defaults to `undefined`] |

### Return type

[**CustomerProfileIntegrationResponseV2**](CustomerProfileIntegrationResponseV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **409** | Too many requests or limit reached - Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#managing-parallel-requests).  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateCustomerProfilesV2

> MultipleCustomerProfileIntegrationResponseV2 updateCustomerProfilesV2(multipleCustomerProfileIntegrationRequest, silent, idempotencyKey)

Update multiple customer profiles

Update (or create) up to 1000 [customer profiles](https://docs.talon.one/docs/dev/concepts/entities/customer-profiles) in 1 request.  The &#x60;integrationId&#x60; must be any identifier that remains stable for the customer. Do not use an ID that the customer can update themselves. For example, you can use a database ID.  A customer profile [can be linked to one or more sessions](https://docs.talon.one/integration-api#tag/Customer-sessions).  &gt; [!note] This endpoint does not trigger the Rule Engine. &gt; To trigger the Rule Engine for customer profile updates, &gt; use the [Update customer profile](#tag/Customer-profiles/operation/updateCustomerProfileV2) endpoint.  &gt; [!note] To make request processing idempotent for this endpoint, include the &#x60;Idempotency-Key&#x60; header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UpdateCustomerProfilesV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // MultipleCustomerProfileIntegrationRequest | body
    multipleCustomerProfileIntegrationRequest: ...,
    // string | Possible values: `yes` or `no`. - `yes`: Increases the performance of the API call by returning a 204 response. - `no`: Returns a 200 response that contains the updated customer profiles.  (optional)
    silent: silent_example,
    // string | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies UpdateCustomerProfilesV2Request;

  try {
    const data = await api.updateCustomerProfilesV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **multipleCustomerProfileIntegrationRequest** | [MultipleCustomerProfileIntegrationRequest](MultipleCustomerProfileIntegrationRequest.md) | body | |
| **silent** | `string` | Possible values: &#x60;yes&#x60; or &#x60;no&#x60;. - &#x60;yes&#x60;: Increases the performance of the API call by returning a 204 response. - &#x60;no&#x60;: Returns a 200 response that contains the updated customer profiles.  | [Optional] [Defaults to `&#39;yes&#39;`] |
| **idempotencyKey** | `string` | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [Optional] [Defaults to `undefined`] |

### Return type

[**MultipleCustomerProfileIntegrationResponseV2**](MultipleCustomerProfileIntegrationResponseV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **204** | No content |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


## updateCustomerSessionV2

> IntegrationStateV2 updateCustomerSessionV2(customerSessionId, integrationRequest, dry, now, idempotencyKey)

Update customer session

Update or create a [customer session](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions).  The endpoint responds with the potential promotion rule [effects](https://docs.talon.one/docs/dev/integration-api/api-effects) that match the current cart.  For example, use this endpoint to share the contents of a customer\&#39;s cart with Talon.One.  &gt; [!note] **Note** &gt; - The currency for the session and the cart items in it is the currency set for the Application linked to this session. &gt; - [Archived campaigns](https://docs.talon.one/docs/product/campaigns/managing-campaigns#archiving-a-campaign) are not considered for rule evaluation.  ### Session management  To use this endpoint, start by learning about [customer sessions](https://docs.talon.one/docs/dev/concepts/entities/customer-sessions) and their states and refer to the &#x60;state&#x60; parameter documentation the request body schema docs below.  ### Sessions and customer profiles  - To link a session to a customer profile, set the &#x60;profileId&#x60; parameter in the request body to a customer profile\&#39;s &#x60;integrationId&#x60;.  - While you can create an anonymous session with &#x60;profileId&#x3D;\&quot;\&quot;&#x60;, we recommend you use a guest ID instead.  - A profile can be linked to simultaneous sessions in different Applications. Either:   - Use unique session integration IDs or,   - Use the same session integration ID across all of the Applications.  &gt; [!note] **Note** &gt; - If the specified profile does not exist, an empty profile is **created automatically**. &gt;   You can update it with [Update customer profile](https://docs.talon.one/integration-api#tag/Customer-profiles/operation/updateCustomerProfileV2). &gt; - Updating a customer session returns a response with the new integration state. Use the &#x60;responseContent&#x60; property to save yourself extra API calls. &gt;   For example, you can get the customer profile details directly without extra requests. &gt; - We recommend sending requests sequentially. See [Managing parallel requests](https://docs.talon.one/docs/dev/getting-started/integration-tutorial#managing-parallel-requests).  For more information, see:  - The introductory video in [Getting started](https://docs.talon.one/docs/dev/getting-started/overview). - The [integration tutorial](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one).  &gt; [!note] To make request processing idempotent for this endpoint, include the &#x60;Idempotency-Key&#x60; header with an idempotency key in requests. Learn more about [idempotency](https://docs.talon.one/integration-api#description/idempotency).

### Example

```ts
import {
  Configuration,
  IntegrationApi,
} from 'talon_one_sdk';
import type { UpdateCustomerSessionV2Request } from 'talon_one_sdk';

async function example() {
  console.log("🚀 Testing talon_one_sdk SDK...");
  const config = new Configuration({ 
    // To configure API key authorization: api_key_v1
    apiKey: "YOUR API KEY",
  });
  const api = new IntegrationApi(config);

  const body = {
    // string | The `integration ID` of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\'s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with `%20`. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp). 
    customerSessionId: customerSessionId_example,
    // IntegrationRequest | body
    integrationRequest: {"customerSession":{"profileId":"382370BKDB946","cartItems":[{"name":"Wireless Bluetooth Headphones","sku":"AUDIO-WH350","quantity":1,"price":79.99,"weight":310},{"name":"USB-C Charging Cable","sku":"CABLE-USBC-2M","quantity":2,"price":15.99,"weight":40}]},"responseContent":["customerSession","customerProfile"]},
    // boolean | Indicates whether to persist the changes. Changes are ignored when `dry=true`.  When set to `true`: - The endpoint considers **only** the payload that you pass when **closing** the session.   When you do not use the `dry` parameter, the endpoint behaves as a typical PUT endpoint. Each update builds upon the previous ones. - You can use the `evaluableCampaignIds` body property to select specific campaigns to run.  [See the docs](https://docs.talon.one/docs/dev/integration-api/dry-requests).  (optional)
    dry: true,
    // Date | A timestamp value of a future date that acts as a current date when included in the query.  Use this parameter, for example, to test campaigns that would be evaluated for this customer session in the future (say, [scheduled campaigns](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-schedule)).  > [!note] **Note** > - It must be an RFC3339 timestamp string. > - It can **only** be a date in the future. > - It can **only** be used if the `dry` parameter in the query is set to `true`.  (optional)
    now: 2013-10-20T19:20:30+01:00,
    // string | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. (optional)
    idempotencyKey: idempotencyKey_example,
  } satisfies UpdateCustomerSessionV2Request;

  try {
    const data = await api.updateCustomerSessionV2(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```

### Parameters


| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **customerSessionId** | `string` | The &#x60;integration ID&#x60; of the customer session. You set this ID when you create a customer session.  You can see existing customer session integration IDs in the Campaign Manager\&#39;s **Sessions** menu, or via the  [List Application session](https://docs.talon.one/management-api#tag/Customer-data/operation/getApplicationSessions) endpoint.  **Notes**: - There is no length limit for this ID. - It must be URL-encoded. For example, replace spaces with &#x60;%20&#x60;. [Learn more](https://www.w3schools.com/tags/ref_urlencode.asp).  | [Defaults to `undefined`] |
| **integrationRequest** | [IntegrationRequest](IntegrationRequest.md) | body | |
| **dry** | `boolean` | Indicates whether to persist the changes. Changes are ignored when &#x60;dry&#x3D;true&#x60;.  When set to &#x60;true&#x60;: - The endpoint considers **only** the payload that you pass when **closing** the session.   When you do not use the &#x60;dry&#x60; parameter, the endpoint behaves as a typical PUT endpoint. Each update builds upon the previous ones. - You can use the &#x60;evaluableCampaignIds&#x60; body property to select specific campaigns to run.  [See the docs](https://docs.talon.one/docs/dev/integration-api/dry-requests).  | [Optional] [Defaults to `undefined`] |
| **now** | `Date` | A timestamp value of a future date that acts as a current date when included in the query.  Use this parameter, for example, to test campaigns that would be evaluated for this customer session in the future (say, [scheduled campaigns](https://docs.talon.one/docs/product/campaigns/settings/managing-campaign-schedule)).  &gt; [!note] **Note** &gt; - It must be an RFC3339 timestamp string. &gt; - It can **only** be a date in the future. &gt; - It can **only** be used if the &#x60;dry&#x60; parameter in the query is set to &#x60;true&#x60;.  | [Optional] [Defaults to `undefined`] |
| **idempotencyKey** | `string` | A unique identifier that enables idempotent processing. Include it to ensure that the request is processed only once, even if you send it several times. | [Optional] [Defaults to `undefined`] |

### Return type

[**IntegrationStateV2**](IntegrationStateV2.md)

### Authorization

[api_key_v1](../README.md#api_key_v1)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | OK |  * Idempotency-Key - The idempotency key used for the request. <br>  * Idempotent-Replayed - Indicates whether the response was replayed from a previously cached request. <br>  * X-Idempotency-Created-At - The date and time when the idempotency record was created. <br>  * X-Idempotency-Expires-At - The date and time when the idempotency record expires. <br>  * X-Idempotency-Fingerprint - The SHA-256 fingerprint of the request payload and metadata. <br>  |
| **400** | Bad request |  -  |
| **401** | Unauthorized - Invalid API key |  -  |
| **409** | Too many requests or limit reached - Avoid parallel requests. See the [docs](https://docs.talon.one/docs/dev/tutorials/integrating-talon-one#managing-parallel-requests).  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)

