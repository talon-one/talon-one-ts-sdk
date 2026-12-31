# Talon.One TypeScript SDK

> [!NOTE]
The legacy version of this SDK is available [here](https://github.com/talon-one/talon_one.js).

This SDK supports all of the operations of Talon.One's Integration API and Management API.

## Migrating from the legacy SDK

See our [migration guide](MIGRATION.md).

## Installation

Install via [npm](https://www.npmjs.com/package/talon_one_sdk):

```shell
npm install talon_one_sdk
```

## About

This TypeScript SDK client supports the [Fetch API](https://fetch.spec.whatwg.org/).

The generated npm module supports the following:

- Environments
  - Node.js
  - Webpack
  - Browserify
- Language levels
  - ES5 (you must have a Promises/A+ library installed)
  - ES6
- Module systems
  - CommonJS
  - ES6 module system

## Development

To build the TypeScript source code, you need to have Node.js and npm installed.
After cloning the repository, navigate to the project directory and run:

```bash
npm install
npm run build
```

## Determining the base URL of the endpoints

The API is available at the same hostname as your Campaign Manager deployment.
For example, if you access the Campaign Manager at `https://yourbaseurl.talon.one`,
the URL for the [Update customer session](https://docs.talon.one/integration-api#operation/updateCustomerSessionV2) endpoint
is `https://yourbaseurl.talon.one/v2/customer_sessions/{Id}`.

## Getting started

### Integration API

The following code shows an example of using the Integration API:

```typescript
import pkg from "talon_one_sdk";
const { IntegrationApi, Configuration } = pkg;

// Configure API client
const configuration = new Configuration({
    basePath: "https://yourbaseurl.talon.one",
    apiKey: (name: string) => {
        if (name === "Authorization") {
            return "ApiKey-v1 dbc644d33aa74d582bd9479c59e16f970fe13bf34a208c39d6c7fa7586968468";
        }
        return "";
    }
});

// Integration API example to send a session update
const integrationApi = new IntegrationApi(configuration);

// Initializing a customer session object
const customerSession = {
  profileId: 'example_prof_id',
  cartItems: [
    {
      name: 'Döner King',
      sku: 'kd-100',
      quantity: 1,
      price: 2.00,
      category: 'pizzas'
    },
    {
      name: 'Spezi 500ml',
      sku: 'sp-50',
      quantity: 1,
      price: 2,
      category: 'beverages'
    },
    {
      name: 'Queen Döner',
      sku: 'qd-100',
      quantity: 1,
      price: 2.50,
      category: 'pizzas'
    },
    {
      name: 'Club Mate 330ml',
      sku: 'cm-33',
      quantity: 1,
      price: 1.80,
      category: 'beverages'
    }
  ],
  couponCodes: [
    'Cool-Summer!'
  ]
};

// Initializing an integration request wrapping the customer session
const integrationRequest = {
    customerSession
};

// Optional list of requested information to be present on the response.
// See src/model/IntegrationRequest#ResponseContentEnum for full list of supported values
// integrationRequest.responseContent = [
//   'customerSession',
//   'customerProfile'
// ]

integrationApi
  .updateCustomerSessionV2({
      customerSessionId: "example_integration_v2_id",
      integrationRequest
  })
  .then(
    data => {
      console.log(JSON.stringify(data, null, 2));

      // Parsing the returned effects list, please consult https://developers.talon.one/Integration-API/handling-effects-v2 for the full list of effects and their corresponding properties
      data.effects?.forEach(effect => {
        switch (effect.effectType) {
          case 'setDiscount':
            // Access the specific effect's properties
            console.log(`Set a discount '${effect.props.name}' of ${effect.props.value}`)
            break
          case 'rejectCoupon':
            // Work with rejectCoupon effect properties
            console.log('Coupon rejected')
            break
        }
      })
    },
    err => {
      console.error(err);
    }
  );
```

### Management API

The following code shows an example of using the Management API:

```typescript
import pkg from "talon_one_sdk";
const { ManagementApi, Configuration } = pkg;

// Configure API client
const configuration = new Configuration({
    basePath: "https://yourbaseurl.talon.one",
    apiKey: (name: string) => {
        if (name === "Authorization") {
            return "ManagementKey-v1 2f0dce055da01ae595005d7d79154bae7448d319d5fc7c5b2951fadd6ba1ea07";
        }
        return "";
    }
});

// Management API example to load application with id 7
const managementApi = new ManagementApi(configuration);

// Calling `getApplication` function with the desired id (7)
managementApi.getApplication({ applicationId: 7 }).then(
  data => {
    console.log(
      "API called successfully. Returned data:\n" + JSON.stringify(data)
    );
  },
  error => {
    console.error("Error while fetching the application:\n" + error);
  }
);
```

## Documentation

### API Endpoints

All URIs are relative to *https://yourbaseurl.talon.one*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*IntegrationApi* | [**activateLoyaltyPoints**](docs/IntegrationApi.md#activateloyaltypoints) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/activate_points | Activate loyalty points
*IntegrationApi* | [**bestPriorPrice**](docs/IntegrationApi.md#bestpriorpriceoperation) | **POST** /v1/best_prior_price | Fetch best prior price
*IntegrationApi* | [**createAudienceV2**](docs/IntegrationApi.md#createaudiencev2) | **POST** /v2/audiences | Create audience
*IntegrationApi* | [**createCouponReservation**](docs/IntegrationApi.md#createcouponreservation) | **POST** /v1/coupon_reservations/{couponValue} | Create coupon reservation
*IntegrationApi* | [**createReferral**](docs/IntegrationApi.md#createreferral) | **POST** /v1/referrals | Create referral code for an advocate
*IntegrationApi* | [**createReferralsForMultipleAdvocates**](docs/IntegrationApi.md#createreferralsformultipleadvocates) | **POST** /v1/referrals_for_multiple_advocates | Create referral codes for multiple advocates
*IntegrationApi* | [**deleteAudienceMembershipsV2**](docs/IntegrationApi.md#deleteaudiencemembershipsv2) | **DELETE** /v2/audiences/{audienceId}/memberships | Delete audience memberships
*IntegrationApi* | [**deleteAudienceV2**](docs/IntegrationApi.md#deleteaudiencev2) | **DELETE** /v2/audiences/{audienceId} | Delete audience
*IntegrationApi* | [**deleteCouponReservation**](docs/IntegrationApi.md#deletecouponreservation) | **DELETE** /v1/coupon_reservations/{couponValue} | Delete coupon reservations
*IntegrationApi* | [**deleteCustomerData**](docs/IntegrationApi.md#deletecustomerdata) | **DELETE** /v1/customer_data/{integrationId} | Delete customer\&#39;s personal data
*IntegrationApi* | [**deleteLoyaltyTransactionsFromLedgers**](docs/IntegrationApi.md#deleteloyaltytransactionsfromledgers) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/delete_transactions | Delete customer\&#39;s transactions from loyalty ledgers
*IntegrationApi* | [**generateLoyaltyCard**](docs/IntegrationApi.md#generateloyaltycard) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/cards | Generate loyalty card
*IntegrationApi* | [**getCustomerAchievementHistory**](docs/IntegrationApi.md#getcustomerachievementhistory) | **GET** /v1/customer_profiles/{integrationId}/achievements/{achievementId} | List customer\&#39;s achievement history
*IntegrationApi* | [**getCustomerAchievements**](docs/IntegrationApi.md#getcustomerachievements) | **GET** /v1/customer_profiles/{integrationId}/achievements | List customer\&#39;s available achievements
*IntegrationApi* | [**getCustomerInventory**](docs/IntegrationApi.md#getcustomerinventory) | **GET** /v1/customer_profiles/{integrationId}/inventory | List customer data
*IntegrationApi* | [**getCustomerRewards**](docs/IntegrationApi.md#getcustomerrewards) | **GET** /v1/customer_profiles/{integrationId}/rewards | List customer\&#39;s rewards
*IntegrationApi* | [**getCustomerSession**](docs/IntegrationApi.md#getcustomersession) | **GET** /v2/customer_sessions/{customerSessionId} | Get customer session
*IntegrationApi* | [**getEventV3**](docs/IntegrationApi.md#geteventv3) | **GET** /v3/events/{integrationId} | Get advanced event
*IntegrationApi* | [**getLoyaltyBalances**](docs/IntegrationApi.md#getloyaltybalances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/balances | Get customer\&#39;s loyalty balances
*IntegrationApi* | [**getLoyaltyCardBalances**](docs/IntegrationApi.md#getloyaltycardbalances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/balances | Get card\&#39;s point balances
*IntegrationApi* | [**getLoyaltyCardPoints**](docs/IntegrationApi.md#getloyaltycardpoints) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/points | List card\&#39;s unused loyalty points
*IntegrationApi* | [**getLoyaltyCardTransactions**](docs/IntegrationApi.md#getloyaltycardtransactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/transactions | List card\&#39;s transactions
*IntegrationApi* | [**getLoyaltyProgramProfilePoints**](docs/IntegrationApi.md#getloyaltyprogramprofilepoints) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/points | List customer\&#39;s unused loyalty points
*IntegrationApi* | [**getLoyaltyProgramProfileTransactions**](docs/IntegrationApi.md#getloyaltyprogramprofiletransactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/transactions | List customer\&#39;s loyalty transactions
*IntegrationApi* | [**getReservedCustomers**](docs/IntegrationApi.md#getreservedcustomers) | **GET** /v1/coupon_reservations/customerprofiles/{couponValue} | List customers that have this coupon reserved
*IntegrationApi* | [**integrationGetAllCampaigns**](docs/IntegrationApi.md#integrationgetallcampaigns) | **GET** /v1/integration/campaigns | List all running campaigns
*IntegrationApi* | [**integrationRewardsCatalog**](docs/IntegrationApi.md#integrationrewardscatalog) | **GET** /v1/rewards/catalog | List rewards in the catalog
*IntegrationApi* | [**integrationUpdateLoyaltyCard**](docs/IntegrationApi.md#integrationupdateloyaltycard) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/update | Update loyalty card
*IntegrationApi* | [**joinLoyaltyProgram**](docs/IntegrationApi.md#joinloyaltyprogram) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/join | Join customer profile to loyalty program
*IntegrationApi* | [**linkLoyaltyCardToProfile**](docs/IntegrationApi.md#linkloyaltycardtoprofile) | **POST** /v2/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/link_profile | Link customer profile to card
*IntegrationApi* | [**reopenCustomerSession**](docs/IntegrationApi.md#reopencustomersession) | **PUT** /v2/customer_sessions/{customerSessionId}/reopen | Reopen customer session
*IntegrationApi* | [**returnCartItems**](docs/IntegrationApi.md#returncartitems) | **POST** /v2/customer_sessions/{customerSessionId}/returns | Return cart items
*IntegrationApi* | [**syncCatalog**](docs/IntegrationApi.md#synccatalog) | **PUT** /v1/catalogs/{catalogId}/sync | Sync cart item catalog
*IntegrationApi* | [**trackEventV2**](docs/IntegrationApi.md#trackeventv2) | **POST** /v2/events | Track event
*IntegrationApi* | [**trackEventV3**](docs/IntegrationApi.md#trackeventv3) | **POST** /v3/events | Track advanced event
*IntegrationApi* | [**unlinkLoyaltyCardFromProfile**](docs/IntegrationApi.md#unlinkloyaltycardfromprofile) | **POST** /v2/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/unlink_profile | Unlink customer profile from a loyalty card
*IntegrationApi* | [**unlockReward**](docs/IntegrationApi.md#unlockreward) | **POST** /v1/rewards/{rewardId}/unlock | Unlock a reward
*IntegrationApi* | [**updateAudienceCustomersAttributes**](docs/IntegrationApi.md#updateaudiencecustomersattributes) | **PUT** /v2/audience_customers/{audienceId}/attributes | Update profile attributes for all customers in audience
*IntegrationApi* | [**updateAudienceV2**](docs/IntegrationApi.md#updateaudiencev2) | **PUT** /v2/audiences/{audienceId} | Update audience name
*IntegrationApi* | [**updateCustomerProfileAudiences**](docs/IntegrationApi.md#updatecustomerprofileaudiences) | **POST** /v2/customer_audiences | Update multiple customer profiles\&#39; audiences
*IntegrationApi* | [**updateCustomerProfileV2**](docs/IntegrationApi.md#updatecustomerprofilev2) | **PUT** /v2/customer_profiles/{integrationId} | Update customer profile
*IntegrationApi* | [**updateCustomerProfilesV2**](docs/IntegrationApi.md#updatecustomerprofilesv2) | **PUT** /v2/customer_profiles | Update multiple customer profiles
*IntegrationApi* | [**updateCustomerSessionV2**](docs/IntegrationApi.md#updatecustomersessionv2) | **PUT** /v2/customer_sessions/{customerSessionId} | Update customer session
*ManagementApi* | [**activateUserByEmail**](docs/ManagementApi.md#activateuserbyemail) | **POST** /v1/users/activate | Enable user by email address
*ManagementApi* | [**addLoyaltyCardPoints**](docs/ManagementApi.md#addloyaltycardpoints) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/add_points | Add points to card
*ManagementApi* | [**addLoyaltyPoints**](docs/ManagementApi.md#addloyaltypoints) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/add_points | Add points to customer profile
*ManagementApi* | [**copyCampaignToApplications**](docs/ManagementApi.md#copycampaigntoapplications) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/copy | Copy the campaign into the specified Application
*ManagementApi* | [**createAccountCollection**](docs/ManagementApi.md#createaccountcollection) | **POST** /v1/collections | Create account-level collection
*ManagementApi* | [**createAchievement**](docs/ManagementApi.md#createachievement) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/achievements | Create achievement
*ManagementApi* | [**createAchievementV2**](docs/ManagementApi.md#createachievementv2) | **POST** /v2/achievements | Create achievement
*ManagementApi* | [**createAdditionalCost**](docs/ManagementApi.md#createadditionalcost) | **POST** /v1/additional_costs | Create additional cost
*ManagementApi* | [**createAttribute**](docs/ManagementApi.md#createattribute) | **POST** /v1/attributes | Create custom attribute
*ManagementApi* | [**createBatchLoyaltyCards**](docs/ManagementApi.md#createbatchloyaltycards) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/cards/batch | Create loyalty cards
*ManagementApi* | [**createCampaign**](docs/ManagementApi.md#createcampaign) | **POST** /v1/applications/{applicationId}/campaigns | Create campaign
*ManagementApi* | [**createCampaignFromTemplate**](docs/ManagementApi.md#createcampaignfromtemplate) | **POST** /v1/applications/{applicationId}/create_campaign_from_template | Create campaign from campaign template
*ManagementApi* | [**createCampaignStoreBudget**](docs/ManagementApi.md#createcampaignstorebudget) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/budgets | Create campaign store budget
*ManagementApi* | [**createCollection**](docs/ManagementApi.md#createcollection) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/collections | Create campaign-level collection
*ManagementApi* | [**createCoupons**](docs/ManagementApi.md#createcoupons) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons | Create coupons
*ManagementApi* | [**createCouponsAsynchronously**](docs/ManagementApi.md#createcouponsasynchronously) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons_async | Create coupons asynchronously
*ManagementApi* | [**createCouponsDeletionJob**](docs/ManagementApi.md#createcouponsdeletionjob) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons_deletion_jobs | Creates a coupon deletion job
*ManagementApi* | [**createCouponsForMultipleRecipients**](docs/ManagementApi.md#createcouponsformultiplerecipients) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons_with_recipients | Create coupons for multiple recipients
*ManagementApi* | [**createInviteEmail**](docs/ManagementApi.md#createinviteemail) | **POST** /v1/invite_emails | Resend invitation email
*ManagementApi* | [**createInviteV2**](docs/ManagementApi.md#createinvitev2) | **POST** /v2/invites | Invite user
*ManagementApi* | [**createPasswordRecoveryEmail**](docs/ManagementApi.md#createpasswordrecoveryemail) | **POST** /v1/password_recovery_emails | Request a password reset
*ManagementApi* | [**createRulesetV2**](docs/ManagementApi.md#createrulesetv2) | **POST** /v2/applications/{applicationId}/campaigns/{campaignId}/rulesets | Create ruleset (V2)
*ManagementApi* | [**createSession**](docs/ManagementApi.md#createsession) | **POST** /v1/sessions | Create session
*ManagementApi* | [**createStore**](docs/ManagementApi.md#createstore) | **POST** /v1/applications/{applicationId}/stores | Create store
*ManagementApi* | [**deactivateUserByEmail**](docs/ManagementApi.md#deactivateuserbyemail) | **POST** /v1/users/deactivate | Disable user by email address
*ManagementApi* | [**deductLoyaltyCardPoints**](docs/ManagementApi.md#deductloyaltycardpoints) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/deduct_points | Deduct points from card
*ManagementApi* | [**deleteAccountCollection**](docs/ManagementApi.md#deleteaccountcollection) | **DELETE** /v1/collections/{collectionId} | Delete account-level collection
*ManagementApi* | [**deleteAchievement**](docs/ManagementApi.md#deleteachievement) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId}/achievements/{achievementId} | Delete achievement
*ManagementApi* | [**deleteAchievementV2**](docs/ManagementApi.md#deleteachievementv2) | **DELETE** /v2/achievements/{achievementId} | Delete achievement
*ManagementApi* | [**deleteCampaign**](docs/ManagementApi.md#deletecampaign) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId} | Delete campaign
*ManagementApi* | [**deleteCampaignStoreBudgets**](docs/ManagementApi.md#deletecampaignstorebudgets) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/budgets | Delete campaign store budgets
*ManagementApi* | [**deleteCollection**](docs/ManagementApi.md#deletecollection) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId}/collections/{collectionId} | Delete campaign-level collection
*ManagementApi* | [**deleteCoupon**](docs/ManagementApi.md#deletecoupon) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons/{couponId} | Delete coupon
*ManagementApi* | [**deleteCoupons**](docs/ManagementApi.md#deletecoupons) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons | Delete coupons
*ManagementApi* | [**deleteLoyaltyCard**](docs/ManagementApi.md#deleteloyaltycard) | **DELETE** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId} | Delete loyalty card
*ManagementApi* | [**deleteReferral**](docs/ManagementApi.md#deletereferral) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId}/referrals/{referralId} | Delete referral
*ManagementApi* | [**deleteStore**](docs/ManagementApi.md#deletestore) | **DELETE** /v1/applications/{applicationId}/stores/{storeId} | Delete store
*ManagementApi* | [**deleteUser**](docs/ManagementApi.md#deleteuser) | **DELETE** /v1/users/{userId} | Delete user
*ManagementApi* | [**deleteUserByEmail**](docs/ManagementApi.md#deleteuserbyemailoperation) | **POST** /v1/users/delete | Delete user by email address
*ManagementApi* | [**destroySession**](docs/ManagementApi.md#destroysession) | **DELETE** /v1/sessions | Destroy session
*ManagementApi* | [**disconnectCampaignStores**](docs/ManagementApi.md#disconnectcampaignstores) | **DELETE** /v1/applications/{applicationId}/campaigns/{campaignId}/stores | Disconnect stores
*ManagementApi* | [**excludePriceHistory**](docs/ManagementApi.md#excludepricehistory) | **POST** /v1/applications/{applicationId}/price_history/exclusions | Exclude price records from price history
*ManagementApi* | [**exportAccountCollectionItems**](docs/ManagementApi.md#exportaccountcollectionitems) | **GET** /v1/collections/{collectionId}/export | Export account-level collection\&#39;s items
*ManagementApi* | [**exportAchievementV2**](docs/ManagementApi.md#exportachievementv2) | **GET** /v2/achievements/{achievementId}/export | Export achievement customer data
*ManagementApi* | [**exportAchievements**](docs/ManagementApi.md#exportachievements) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/achievements/{achievementId}/export | Export achievement customer data
*ManagementApi* | [**exportApplicationCampaignAnalytics**](docs/ManagementApi.md#exportapplicationcampaignanalytics) | **GET** /v1/applications/{applicationId}/campaign_analytics/export | Export Application analytics aggregated by campaign
*ManagementApi* | [**exportAudiencesMemberships**](docs/ManagementApi.md#exportaudiencesmemberships) | **GET** /v1/audiences/{audienceId}/memberships/export | Export audience members
*ManagementApi* | [**exportCampaignStoreBudgets**](docs/ManagementApi.md#exportcampaignstorebudgets) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/budgets/export | Export campaign store budgets
*ManagementApi* | [**exportCampaignStores**](docs/ManagementApi.md#exportcampaignstores) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/export | Export stores
*ManagementApi* | [**exportCampaignValueMap**](docs/ManagementApi.md#exportcampaignvaluemap) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/value_maps/{valueMapId}/export | Export campaign value map
*ManagementApi* | [**exportCollectionItems**](docs/ManagementApi.md#exportcollectionitems) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/collections/{collectionId}/export | Export campaign-level collection\&#39;s items
*ManagementApi* | [**exportCoupons**](docs/ManagementApi.md#exportcoupons) | **GET** /v1/applications/{applicationId}/export_coupons | Export coupons
*ManagementApi* | [**exportCustomerSessions**](docs/ManagementApi.md#exportcustomersessions) | **GET** /v1/applications/{applicationId}/export_customer_sessions | Export customer sessions
*ManagementApi* | [**exportCustomersTiers**](docs/ManagementApi.md#exportcustomerstiers) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/export_customers_tiers | Export customers\&#39; tier data
*ManagementApi* | [**exportEffects**](docs/ManagementApi.md#exporteffects) | **GET** /v1/applications/{applicationId}/export_effects | Export triggered effects
*ManagementApi* | [**exportLoyaltyBalance**](docs/ManagementApi.md#exportloyaltybalance) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/export_customer_balance | Export customer loyalty balance to CSV
*ManagementApi* | [**exportLoyaltyBalances**](docs/ManagementApi.md#exportloyaltybalances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/export_customer_balances | Export customer loyalty balances
*ManagementApi* | [**exportLoyaltyCardBalances**](docs/ManagementApi.md#exportloyaltycardbalances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/export_card_balances | Export all card transaction logs
*ManagementApi* | [**exportLoyaltyCardLedger**](docs/ManagementApi.md#exportloyaltycardledger) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/export_log | Export card\&#39;s ledger log
*ManagementApi* | [**exportLoyaltyCards**](docs/ManagementApi.md#exportloyaltycards) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/export | Export loyalty cards
*ManagementApi* | [**exportLoyaltyJoinDates**](docs/ManagementApi.md#exportloyaltyjoindates) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/export_join_dates | Export customers\&#39; loyalty program join dates
*ManagementApi* | [**exportLoyaltyLedger**](docs/ManagementApi.md#exportloyaltyledger) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/export_log | Export customer\&#39;s transaction logs
*ManagementApi* | [**exportPoolGiveaways**](docs/ManagementApi.md#exportpoolgiveaways) | **GET** /v1/giveaways/pools/{poolId}/export | Export giveaway codes of a giveaway pool
*ManagementApi* | [**exportReferrals**](docs/ManagementApi.md#exportreferrals) | **GET** /v1/applications/{applicationId}/export_referrals | Export referrals
*ManagementApi* | [**generateCouponRejections**](docs/ManagementApi.md#generatecouponrejections) | **GET** /v1/coupon_rejections | Summarize coupon redemption failures in session
*ManagementApi* | [**getAccessLogsWithoutTotalCount**](docs/ManagementApi.md#getaccesslogswithouttotalcount) | **GET** /v1/applications/{applicationId}/access_logs/no_total | Get access logs for Application
*ManagementApi* | [**getAccount**](docs/ManagementApi.md#getaccount) | **GET** /v1/accounts/{accountId} | Get account details
*ManagementApi* | [**getAccountAnalytics**](docs/ManagementApi.md#getaccountanalytics) | **GET** /v1/accounts/{accountId}/analytics | Get account analytics
*ManagementApi* | [**getAccountCollection**](docs/ManagementApi.md#getaccountcollection) | **GET** /v1/collections/{collectionId} | Get account-level collection
*ManagementApi* | [**getAchievement**](docs/ManagementApi.md#getachievement) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/achievements/{achievementId} | Get achievement
*ManagementApi* | [**getAchievementV2**](docs/ManagementApi.md#getachievementv2) | **GET** /v2/achievements/{achievementId} | Get achievement
*ManagementApi* | [**getAdditionalCost**](docs/ManagementApi.md#getadditionalcost) | **GET** /v1/additional_costs/{additionalCostId} | Get additional cost
*ManagementApi* | [**getAdditionalCosts**](docs/ManagementApi.md#getadditionalcosts) | **GET** /v1/additional_costs | List additional costs
*ManagementApi* | [**getApplication**](docs/ManagementApi.md#getapplication) | **GET** /v1/applications/{applicationId} | Get Application
*ManagementApi* | [**getApplicationApiHealth**](docs/ManagementApi.md#getapplicationapihealth) | **GET** /v1/applications/{applicationId}/health_report | Get Application health
*ManagementApi* | [**getApplicationCartItemFilterExpression**](docs/ManagementApi.md#getapplicationcartitemfilterexpression) | **GET** /v1/applications/{applicationId}/cart_item_filters/{cartItemFilterId}/expressions/{expressionId} | Get Application cart item filter expression
*ManagementApi* | [**getApplicationCustomer**](docs/ManagementApi.md#getapplicationcustomer) | **GET** /v1/applications/{applicationId}/customers/{customerId} | Get application\&#39;s customer
*ManagementApi* | [**getApplicationCustomerFriends**](docs/ManagementApi.md#getapplicationcustomerfriends) | **GET** /v1/applications/{applicationId}/profile/{integrationId}/friends | List friends referred by customer profile
*ManagementApi* | [**getApplicationCustomers**](docs/ManagementApi.md#getapplicationcustomers) | **GET** /v1/applications/{applicationId}/customers | List application\&#39;s customers
*ManagementApi* | [**getApplicationCustomersByAttributes**](docs/ManagementApi.md#getapplicationcustomersbyattributes) | **POST** /v1/applications/{applicationId}/customer_search | List application customers matching the given attributes
*ManagementApi* | [**getApplicationEventTypes**](docs/ManagementApi.md#getapplicationeventtypes) | **GET** /v1/applications/{applicationId}/event_types | List Applications event types
*ManagementApi* | [**getApplicationEventsWithoutTotalCount**](docs/ManagementApi.md#getapplicationeventswithouttotalcount) | **GET** /v1/applications/{applicationId}/events/no_total | List Applications events
*ManagementApi* | [**getApplicationSession**](docs/ManagementApi.md#getapplicationsession) | **GET** /v1/applications/{applicationId}/sessions/{sessionId} | Get Application session
*ManagementApi* | [**getApplicationSessions**](docs/ManagementApi.md#getapplicationsessions) | **GET** /v1/applications/{applicationId}/sessions | List Application sessions
*ManagementApi* | [**getApplicationSessionsByCustomerAttributes**](docs/ManagementApi.md#getapplicationsessionsbycustomerattributes) | **POST** /v1/applications/{applicationId}/sessions_search | List Application sessions matching the given customer attributes
*ManagementApi* | [**getApplications**](docs/ManagementApi.md#getapplications) | **GET** /v1/applications | List Applications
*ManagementApi* | [**getAttribute**](docs/ManagementApi.md#getattribute) | **GET** /v1/attributes/{attributeId} | Get custom attribute
*ManagementApi* | [**getAttributes**](docs/ManagementApi.md#getattributes) | **GET** /v1/attributes | List custom attributes
*ManagementApi* | [**getAudienceMemberships**](docs/ManagementApi.md#getaudiencememberships) | **GET** /v1/audiences/{audienceId}/memberships | List audience members
*ManagementApi* | [**getAudiences**](docs/ManagementApi.md#getaudiences) | **GET** /v1/audiences | List audiences
*ManagementApi* | [**getAudiencesAnalytics**](docs/ManagementApi.md#getaudiencesanalytics) | **GET** /v1/audiences/analytics | List audience analytics
*ManagementApi* | [**getCampaign**](docs/ManagementApi.md#getcampaign) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId} | Get campaign
*ManagementApi* | [**getCampaignAnalytics**](docs/ManagementApi.md#getcampaignanalytics) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/analytics | Get analytics of campaigns
*ManagementApi* | [**getCampaignByAttributes**](docs/ManagementApi.md#getcampaignbyattributes) | **POST** /v1/applications/{applicationId}/campaigns_search | List campaigns that match the given attributes
*ManagementApi* | [**getCampaignGroup**](docs/ManagementApi.md#getcampaigngroup) | **GET** /v1/campaign_groups/{campaignGroupId} | Get campaign access group
*ManagementApi* | [**getCampaignGroups**](docs/ManagementApi.md#getcampaigngroups) | **GET** /v1/campaign_groups | List campaign access groups
*ManagementApi* | [**getCampaignTemplates**](docs/ManagementApi.md#getcampaigntemplates) | **GET** /v1/campaign_templates | List campaign templates
*ManagementApi* | [**getCampaigns**](docs/ManagementApi.md#getcampaigns) | **GET** /v1/applications/{applicationId}/campaigns | List campaigns
*ManagementApi* | [**getChanges**](docs/ManagementApi.md#getchanges) | **GET** /v1/changes | Get audit logs for an account
*ManagementApi* | [**getCollection**](docs/ManagementApi.md#getcollection) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/collections/{collectionId} | Get campaign-level collection
*ManagementApi* | [**getCollectionItems**](docs/ManagementApi.md#getcollectionitems) | **GET** /v1/collections/{collectionId}/items | Get collection items
*ManagementApi* | [**getCouponsWithoutTotalCount**](docs/ManagementApi.md#getcouponswithouttotalcount) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons/no_total | List coupons
*ManagementApi* | [**getCurrentRevision**](docs/ManagementApi.md#getcurrentrevision) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/revisions/current | Get current revision version
*ManagementApi* | [**getCustomerActivityReport**](docs/ManagementApi.md#getcustomeractivityreport) | **GET** /v1/applications/{applicationId}/customer_activity_reports/{customerId} | Get customer\&#39;s activity report
*ManagementApi* | [**getCustomerActivityReportsWithoutTotalCount**](docs/ManagementApi.md#getcustomeractivityreportswithouttotalcount) | **GET** /v1/applications/{applicationId}/customer_activity_reports/no_total | Get Activity Reports for Application Customers
*ManagementApi* | [**getCustomerAnalytics**](docs/ManagementApi.md#getcustomeranalytics) | **GET** /v1/applications/{applicationId}/customers/{customerId}/analytics | Get customer\&#39;s analytics report
*ManagementApi* | [**getCustomerProfile**](docs/ManagementApi.md#getcustomerprofile) | **GET** /v1/customers/{customerId} | Get customer profile
*ManagementApi* | [**getCustomerProfileAchievementProgress**](docs/ManagementApi.md#getcustomerprofileachievementprogress) | **GET** /v1/applications/{applicationId}/achievement_progress/{integrationId} | List customer achievements
*ManagementApi* | [**getCustomerProfiles**](docs/ManagementApi.md#getcustomerprofiles) | **GET** /v1/customers/no_total | List customer profiles
*ManagementApi* | [**getCustomersByAttributes**](docs/ManagementApi.md#getcustomersbyattributes) | **POST** /v1/customer_search/no_total | List customer profiles matching the given attributes
*ManagementApi* | [**getDashboardStatistics**](docs/ManagementApi.md#getdashboardstatistics) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/dashboard | Get statistics for loyalty dashboard
*ManagementApi* | [**getEventTypes**](docs/ManagementApi.md#geteventtypes) | **GET** /v1/event_types | List event types
*ManagementApi* | [**getExperiment**](docs/ManagementApi.md#getexperiment) | **GET** /v1/applications/{applicationId}/experiments/{experimentId} | Get experiment in Application
*ManagementApi* | [**getExports**](docs/ManagementApi.md#getexports) | **GET** /v1/exports | Get exports
*ManagementApi* | [**getGiveawaysPool**](docs/ManagementApi.md#getgiveawayspool) | **GET** /v1/giveaways/pools/{poolId} | Get giveaway pool
*ManagementApi* | [**getLoyaltyCard**](docs/ManagementApi.md#getloyaltycard) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId} | Get loyalty card
*ManagementApi* | [**getLoyaltyCardTransactionLogs**](docs/ManagementApi.md#getloyaltycardtransactionlogs) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/logs | List card\&#39;s transactions (Management API)
*ManagementApi* | [**getLoyaltyCards**](docs/ManagementApi.md#getloyaltycards) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/cards | List loyalty cards
*ManagementApi* | [**getLoyaltyLedgerBalances**](docs/ManagementApi.md#getloyaltyledgerbalances) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/ledger_balances | Get customer\&#39;s loyalty balances (Management API)
*ManagementApi* | [**getLoyaltyPoints**](docs/ManagementApi.md#getloyaltypoints) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId} | Get customer\&#39;s full loyalty ledger
*ManagementApi* | [**getLoyaltyProgram**](docs/ManagementApi.md#getloyaltyprogram) | **GET** /v1/loyalty_programs/{loyaltyProgramId} | Get loyalty program
*ManagementApi* | [**getLoyaltyProgramProfileLedgerTransactions**](docs/ManagementApi.md#getloyaltyprogramprofileledgertransactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/ledger_transactions | List customer\&#39;s loyalty transactions (Management API)
*ManagementApi* | [**getLoyaltyProgramTransactions**](docs/ManagementApi.md#getloyaltyprogramtransactions) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/transactions | List loyalty program transactions
*ManagementApi* | [**getLoyaltyPrograms**](docs/ManagementApi.md#getloyaltyprograms) | **GET** /v1/loyalty_programs | List loyalty programs
*ManagementApi* | [**getLoyaltyStatistics**](docs/ManagementApi.md#getloyaltystatistics) | **GET** /v1/loyalty_programs/{loyaltyProgramId}/statistics | Get loyalty program statistics
*ManagementApi* | [**getMessageLogs**](docs/ManagementApi.md#getmessagelogs) | **GET** /v1/message_logs | List message log entries
*ManagementApi* | [**getReferralsWithoutTotalCount**](docs/ManagementApi.md#getreferralswithouttotalcount) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/referrals/no_total | List referrals
*ManagementApi* | [**getRoleV2**](docs/ManagementApi.md#getrolev2) | **GET** /v2/roles/{roleId} | Get role
*ManagementApi* | [**getRuleset**](docs/ManagementApi.md#getruleset) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/rulesets/{rulesetId} | Get ruleset
*ManagementApi* | [**getRulesetV2**](docs/ManagementApi.md#getrulesetv2) | **GET** /v2/applications/{applicationId}/campaigns/{campaignId}/rulesets/{rulesetId} | Get ruleset (V2)
*ManagementApi* | [**getRulesets**](docs/ManagementApi.md#getrulesets) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/rulesets | List campaign rulesets
*ManagementApi* | [**getStore**](docs/ManagementApi.md#getstore) | **GET** /v1/applications/{applicationId}/stores/{storeId} | Get store
*ManagementApi* | [**getUser**](docs/ManagementApi.md#getuser) | **GET** /v1/users/{userId} | Get user
*ManagementApi* | [**getUsers**](docs/ManagementApi.md#getusers) | **GET** /v1/users | List users in account
*ManagementApi* | [**getWebhook**](docs/ManagementApi.md#getwebhook) | **GET** /v1/webhooks/{webhookId} | Get webhook
*ManagementApi* | [**getWebhooks**](docs/ManagementApi.md#getwebhooks) | **GET** /v1/webhooks | List webhooks
*ManagementApi* | [**importAccountCollection**](docs/ManagementApi.md#importaccountcollection) | **POST** /v1/collections/{collectionId}/import | Import data into existing account-level collection
*ManagementApi* | [**importAllowedList**](docs/ManagementApi.md#importallowedlist) | **POST** /v1/attributes/{attributeId}/allowed_list/import | Import allowed values for attribute
*ManagementApi* | [**importAudiencesMemberships**](docs/ManagementApi.md#importaudiencesmemberships) | **POST** /v1/audiences/{audienceId}/memberships/import | Import audience members
*ManagementApi* | [**importCampaignStoreBudget**](docs/ManagementApi.md#importcampaignstorebudget) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/budgets/import | Import campaign store budgets
*ManagementApi* | [**importCampaignStores**](docs/ManagementApi.md#importcampaignstores) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/import | Import stores
*ManagementApi* | [**importCollection**](docs/ManagementApi.md#importcollection) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/collections/{collectionId}/import | Import data into existing campaign-level collection
*ManagementApi* | [**importCoupons**](docs/ManagementApi.md#importcoupons) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/import_coupons | Import coupons
*ManagementApi* | [**importLoyaltyCards**](docs/ManagementApi.md#importloyaltycards) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/import_cards | Import loyalty cards
*ManagementApi* | [**importLoyaltyCustomersTiers**](docs/ManagementApi.md#importloyaltycustomerstiers) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/import_customers_tiers | Import customers into loyalty tiers
*ManagementApi* | [**importLoyaltyJoinDates**](docs/ManagementApi.md#importloyaltyjoindates) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/import_join_dates | Import join dates for a loyalty program
*ManagementApi* | [**importLoyaltyPoints**](docs/ManagementApi.md#importloyaltypoints) | **POST** /v1/loyalty_programs/{loyaltyProgramId}/import_points | Import loyalty points
*ManagementApi* | [**importPoolGiveaways**](docs/ManagementApi.md#importpoolgiveaways) | **POST** /v1/giveaways/pools/{poolId}/import | Import giveaway codes into a giveaway pool
*ManagementApi* | [**importReferrals**](docs/ManagementApi.md#importreferrals) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/import_referrals | Import referrals
*ManagementApi* | [**inviteUserExternal**](docs/ManagementApi.md#inviteuserexternal) | **POST** /v1/users/invite | Invite user from identity provider
*ManagementApi* | [**listAccountCollections**](docs/ManagementApi.md#listaccountcollections) | **GET** /v1/collections | List collections in account
*ManagementApi* | [**listAchievements**](docs/ManagementApi.md#listachievements) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/achievements | List achievements
*ManagementApi* | [**listAchievementsV2**](docs/ManagementApi.md#listachievementsv2) | **GET** /v2/achievements | List achievements
*ManagementApi* | [**listAllRolesV2**](docs/ManagementApi.md#listallrolesv2) | **GET** /v2/roles | List roles
*ManagementApi* | [**listApplicationCartItemFilters**](docs/ManagementApi.md#listapplicationcartitemfilters) | **GET** /v1/applications/{applicationId}/cart_item_filters | List Application cart item filters
*ManagementApi* | [**listCampaignStoreBudgetLimits**](docs/ManagementApi.md#listcampaignstorebudgetlimits) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/budgets | List campaign store budget limits
*ManagementApi* | [**listCatalogItems**](docs/ManagementApi.md#listcatalogitems) | **GET** /v1/catalogs/{catalogId}/items | List items in a catalog
*ManagementApi* | [**listCollections**](docs/ManagementApi.md#listcollections) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/collections | List collections in campaign
*ManagementApi* | [**listCollectionsInApplication**](docs/ManagementApi.md#listcollectionsinapplication) | **GET** /v1/applications/{applicationId}/collections | List collections in Application
*ManagementApi* | [**listExperiments**](docs/ManagementApi.md#listexperiments) | **GET** /v1/applications/{applicationId}/experiments | List experiments
*ManagementApi* | [**listGiveawaysPool**](docs/ManagementApi.md#listgiveawayspool) | **GET** /v1/giveaways/pools | List giveaway pools
*ManagementApi* | [**listStores**](docs/ManagementApi.md#liststores) | **GET** /v1/applications/{applicationId}/stores | List stores
*ManagementApi* | [**oktaEventHandlerChallenge**](docs/ManagementApi.md#oktaeventhandlerchallenge) | **GET** /v1/provisioning/okta | Validate Okta API ownership
*ManagementApi* | [**priceHistory**](docs/ManagementApi.md#pricehistoryoperation) | **POST** /v1/applications/{applicationId}/price_history | Get summary of price history
*ManagementApi* | [**removeLoyaltyPoints**](docs/ManagementApi.md#removeloyaltypoints) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/profile/{integrationId}/deduct_points | Deduct points from customer profile
*ManagementApi* | [**resetPassword**](docs/ManagementApi.md#resetpassword) | **POST** /v1/reset_password | Reset password
*ManagementApi* | [**scimCreateGroup**](docs/ManagementApi.md#scimcreategroup) | **POST** /v1/provisioning/scim/Groups | Create SCIM group
*ManagementApi* | [**scimCreateUser**](docs/ManagementApi.md#scimcreateuser) | **POST** /v1/provisioning/scim/Users | Create SCIM user
*ManagementApi* | [**scimDeleteGroup**](docs/ManagementApi.md#scimdeletegroup) | **DELETE** /v1/provisioning/scim/Groups/{groupId} | Delete SCIM group
*ManagementApi* | [**scimDeleteUser**](docs/ManagementApi.md#scimdeleteuser) | **DELETE** /v1/provisioning/scim/Users/{userId} | Delete SCIM user
*ManagementApi* | [**scimGetGroup**](docs/ManagementApi.md#scimgetgroup) | **GET** /v1/provisioning/scim/Groups/{groupId} | Get SCIM group
*ManagementApi* | [**scimGetGroups**](docs/ManagementApi.md#scimgetgroups) | **GET** /v1/provisioning/scim/Groups | List SCIM groups
*ManagementApi* | [**scimGetResourceTypes**](docs/ManagementApi.md#scimgetresourcetypes) | **GET** /v1/provisioning/scim/ResourceTypes | List supported SCIM resource types
*ManagementApi* | [**scimGetSchemas**](docs/ManagementApi.md#scimgetschemas) | **GET** /v1/provisioning/scim/Schemas | List supported SCIM schemas
*ManagementApi* | [**scimGetServiceProviderConfig**](docs/ManagementApi.md#scimgetserviceproviderconfig) | **GET** /v1/provisioning/scim/ServiceProviderConfig | Get SCIM service provider configuration
*ManagementApi* | [**scimGetUser**](docs/ManagementApi.md#scimgetuser) | **GET** /v1/provisioning/scim/Users/{userId} | Get SCIM user
*ManagementApi* | [**scimGetUsers**](docs/ManagementApi.md#scimgetusers) | **GET** /v1/provisioning/scim/Users | List SCIM users
*ManagementApi* | [**scimPatchGroup**](docs/ManagementApi.md#scimpatchgroup) | **PATCH** /v1/provisioning/scim/Groups/{groupId} | Update SCIM group attributes
*ManagementApi* | [**scimPatchUser**](docs/ManagementApi.md#scimpatchuser) | **PATCH** /v1/provisioning/scim/Users/{userId} | Update SCIM user attributes
*ManagementApi* | [**scimReplaceGroupAttributes**](docs/ManagementApi.md#scimreplacegroupattributes) | **PUT** /v1/provisioning/scim/Groups/{groupId} | Update SCIM group
*ManagementApi* | [**scimReplaceUserAttributes**](docs/ManagementApi.md#scimreplaceuserattributes) | **PUT** /v1/provisioning/scim/Users/{userId} | Update SCIM user
*ManagementApi* | [**searchCouponsAdvancedApplicationWideWithoutTotalCount**](docs/ManagementApi.md#searchcouponsadvancedapplicationwidewithouttotalcount) | **POST** /v1/applications/{applicationId}/coupons_search_advanced/no_total | List coupons that match the given attributes (without total count)
*ManagementApi* | [**searchCouponsAdvancedWithoutTotalCount**](docs/ManagementApi.md#searchcouponsadvancedwithouttotalcount) | **POST** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons_search_advanced/no_total | List coupons that match the given attributes in campaign (without total count)
*ManagementApi* | [**summarizeCampaignStoreBudget**](docs/ManagementApi.md#summarizecampaignstorebudget) | **GET** /v1/applications/{applicationId}/campaigns/{campaignId}/stores/budgets/summary | Get summary of campaign store budgets
*ManagementApi* | [**transferLoyaltyCard**](docs/ManagementApi.md#transferloyaltycard) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId}/transfer | Transfer card data
*ManagementApi* | [**updateAccountCollection**](docs/ManagementApi.md#updateaccountcollection) | **PUT** /v1/collections/{collectionId} | Update account-level collection
*ManagementApi* | [**updateAchievement**](docs/ManagementApi.md#updateachievement) | **PUT** /v1/applications/{applicationId}/campaigns/{campaignId}/achievements/{achievementId} | Update achievement
*ManagementApi* | [**updateAchievementV2**](docs/ManagementApi.md#updateachievementv2) | **PUT** /v2/achievements/{achievementId} | Update achievement
*ManagementApi* | [**updateAdditionalCost**](docs/ManagementApi.md#updateadditionalcost) | **PUT** /v1/additional_costs/{additionalCostId} | Update additional cost
*ManagementApi* | [**updateAttribute**](docs/ManagementApi.md#updateattribute) | **PUT** /v1/attributes/{attributeId} | Update custom attribute
*ManagementApi* | [**updateCampaign**](docs/ManagementApi.md#updatecampaign) | **PUT** /v1/applications/{applicationId}/campaigns/{campaignId} | Update campaign
*ManagementApi* | [**updateCollection**](docs/ManagementApi.md#updatecollection) | **PUT** /v1/applications/{applicationId}/campaigns/{campaignId}/collections/{collectionId} | Update campaign-level collection\&#39;s description
*ManagementApi* | [**updateCoupon**](docs/ManagementApi.md#updatecoupon) | **PUT** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons/{couponId} | Update coupon
*ManagementApi* | [**updateCouponBatch**](docs/ManagementApi.md#updatecouponbatch) | **PUT** /v1/applications/{applicationId}/campaigns/{campaignId}/coupons | Update coupons
*ManagementApi* | [**updateLoyaltyCard**](docs/ManagementApi.md#updateloyaltycardoperation) | **PUT** /v1/loyalty_programs/{loyaltyProgramId}/cards/{loyaltyCardId} | Update loyalty card
*ManagementApi* | [**updateReferral**](docs/ManagementApi.md#updatereferral) | **PUT** /v1/applications/{applicationId}/campaigns/{campaignId}/referrals/{referralId} | Update referral
*ManagementApi* | [**updateRoleV2**](docs/ManagementApi.md#updaterolev2) | **PUT** /v2/roles/{roleId} | Update role
*ManagementApi* | [**updateStore**](docs/ManagementApi.md#updatestore) | **PUT** /v1/applications/{applicationId}/stores/{storeId} | Update store
*ManagementApi* | [**updateUser**](docs/ManagementApi.md#updateuser) | **PUT** /v1/users/{userId} | Update user


### Models

- [APIError](docs/APIError.md)
- [AcceptCouponEffectProps](docs/AcceptCouponEffectProps.md)
- [AcceptReferralEffectProps](docs/AcceptReferralEffectProps.md)
- [AccessLogEntry](docs/AccessLogEntry.md)
- [Account](docs/Account.md)
- [AccountAdditionalCost](docs/AccountAdditionalCost.md)
- [AccountAnalytics](docs/AccountAnalytics.md)
- [AccountDashboardStatistic](docs/AccountDashboardStatistic.md)
- [AccountDashboardStatisticCampaigns](docs/AccountDashboardStatisticCampaigns.md)
- [AccountDashboardStatisticDiscount](docs/AccountDashboardStatisticDiscount.md)
- [AccountDashboardStatisticLoyaltyPoints](docs/AccountDashboardStatisticLoyaltyPoints.md)
- [AccountDashboardStatisticReferrals](docs/AccountDashboardStatisticReferrals.md)
- [AccountDashboardStatisticRevenue](docs/AccountDashboardStatisticRevenue.md)
- [AccountEntity](docs/AccountEntity.md)
- [AccountLimits](docs/AccountLimits.md)
- [Achievement](docs/Achievement.md)
- [AchievementAdditionalProperties](docs/AchievementAdditionalProperties.md)
- [AchievementAdditionalPropertiesV2](docs/AchievementAdditionalPropertiesV2.md)
- [AchievementBase](docs/AchievementBase.md)
- [AchievementBaseV2](docs/AchievementBaseV2.md)
- [AchievementBlockReference](docs/AchievementBlockReference.md)
- [AchievementProgress](docs/AchievementProgress.md)
- [AchievementProgressWithDefinition](docs/AchievementProgressWithDefinition.md)
- [AchievementReference](docs/AchievementReference.md)
- [AchievementStatusEntry](docs/AchievementStatusEntry.md)
- [AchievementV2](docs/AchievementV2.md)
- [ActivateLoyaltyPoints](docs/ActivateLoyaltyPoints.md)
- [ActivateLoyaltyPointsResponse](docs/ActivateLoyaltyPointsResponse.md)
- [ActivateUserRequest](docs/ActivateUserRequest.md)
- [AddFreeItemEffectProps](docs/AddFreeItemEffectProps.md)
- [AddItemCatalogAction](docs/AddItemCatalogAction.md)
- [AddLoyaltyPoints](docs/AddLoyaltyPoints.md)
- [AddLoyaltyPointsEffectProps](docs/AddLoyaltyPointsEffectProps.md)
- [AddLoyaltyPointsSupport](docs/AddLoyaltyPointsSupport.md)
- [AddPriceAdjustmentCatalogAction](docs/AddPriceAdjustmentCatalogAction.md)
- [AddToAudienceEffectProps](docs/AddToAudienceEffectProps.md)
- [AddedDeductedPointsBalancesAction](docs/AddedDeductedPointsBalancesAction.md)
- [AdditionalCampaignProperties](docs/AdditionalCampaignProperties.md)
- [AdditionalCost](docs/AdditionalCost.md)
- [AdditionalCostReference](docs/AdditionalCostReference.md)
- [AdjustmentDetails](docs/AdjustmentDetails.md)
- [AnalyticsDataPoint](docs/AnalyticsDataPoint.md)
- [AnalyticsDataPointWithTrend](docs/AnalyticsDataPointWithTrend.md)
- [AnalyticsDataPointWithTrendAndInfluencedRate](docs/AnalyticsDataPointWithTrendAndInfluencedRate.md)
- [AnalyticsDataPointWithTrendAndUplift](docs/AnalyticsDataPointWithTrendAndUplift.md)
- [AnalyticsProduct](docs/AnalyticsProduct.md)
- [AnalyticsSKU](docs/AnalyticsSKU.md)
- [Application](docs/Application.md)
- [ApplicationAPIKey](docs/ApplicationAPIKey.md)
- [ApplicationAnalyticsDataPoint](docs/ApplicationAnalyticsDataPoint.md)
- [ApplicationApiHealth](docs/ApplicationApiHealth.md)
- [ApplicationCIF](docs/ApplicationCIF.md)
- [ApplicationCIFExpression](docs/ApplicationCIFExpression.md)
- [ApplicationCIFReferences](docs/ApplicationCIFReferences.md)
- [ApplicationCampaignAnalytics](docs/ApplicationCampaignAnalytics.md)
- [ApplicationCampaignStats](docs/ApplicationCampaignStats.md)
- [ApplicationCustomer](docs/ApplicationCustomer.md)
- [ApplicationCustomerEntity](docs/ApplicationCustomerEntity.md)
- [ApplicationEntity](docs/ApplicationEntity.md)
- [ApplicationEvent](docs/ApplicationEvent.md)
- [ApplicationMembership](docs/ApplicationMembership.md)
- [ApplicationReferee](docs/ApplicationReferee.md)
- [ApplicationSession](docs/ApplicationSession.md)
- [ApplicationSessionEntity](docs/ApplicationSessionEntity.md)
- [ApplicationStoreEntity](docs/ApplicationStoreEntity.md)
- [ArchiveDigitalPassTemplateResponse](docs/ArchiveDigitalPassTemplateResponse.md)
- [AsyncCouponCreationResponse](docs/AsyncCouponCreationResponse.md)
- [AsyncCouponDeletionJobResponse](docs/AsyncCouponDeletionJobResponse.md)
- [AsyncCouponsCreatedNotification](docs/AsyncCouponsCreatedNotification.md)
- [Attribute](docs/Attribute.md)
- [AttributeBlockReference](docs/AttributeBlockReference.md)
- [AttributesMandatory](docs/AttributesMandatory.md)
- [AttributesSettings](docs/AttributesSettings.md)
- [Audience](docs/Audience.md)
- [AudienceAnalytics](docs/AudienceAnalytics.md)
- [AudienceBlockReference](docs/AudienceBlockReference.md)
- [AudienceCustomer](docs/AudienceCustomer.md)
- [AudienceIntegrationID](docs/AudienceIntegrationID.md)
- [AudienceMembership](docs/AudienceMembership.md)
- [AudienceReference](docs/AudienceReference.md)
- [AwardDiscountAdditionalCostTarget](docs/AwardDiscountAdditionalCostTarget.md)
- [AwardDiscountAdditionalCostTargetTarget](docs/AwardDiscountAdditionalCostTargetTarget.md)
- [AwardDiscountAllItemsTarget](docs/AwardDiscountAllItemsTarget.md)
- [AwardDiscountBlock](docs/AwardDiscountBlock.md)
- [AwardDiscountBlock1Value](docs/AwardDiscountBlock1Value.md)
- [AwardDiscountBundleItem](docs/AwardDiscountBundleItem.md)
- [AwardDiscountBundleItemByAttribute](docs/AwardDiscountBundleItemByAttribute.md)
- [AwardDiscountBundleItemByIndex](docs/AwardDiscountBundleItemByIndex.md)
- [AwardDiscountBundleTarget](docs/AwardDiscountBundleTarget.md)
- [AwardDiscountCartTarget](docs/AwardDiscountCartTarget.md)
- [AwardDiscountGlobalFilterTarget](docs/AwardDiscountGlobalFilterTarget.md)
- [AwardDiscountSelectorTarget](docs/AwardDiscountSelectorTarget.md)
- [AwardDiscountTarget](docs/AwardDiscountTarget.md)
- [AwardGiveawayBlock](docs/AwardGiveawayBlock.md)
- [AwardGiveawayEffectProps](docs/AwardGiveawayEffectProps.md)
- [AwardItemBlock](docs/AwardItemBlock.md)
- [AwardLoyaltyPointsAllItemsTarget](docs/AwardLoyaltyPointsAllItemsTarget.md)
- [AwardLoyaltyPointsBlock](docs/AwardLoyaltyPointsBlock.md)
- [AwardLoyaltyPointsBlock1Value](docs/AwardLoyaltyPointsBlock1Value.md)
- [AwardLoyaltyPointsBundleTarget](docs/AwardLoyaltyPointsBundleTarget.md)
- [AwardLoyaltyPointsCartTarget](docs/AwardLoyaltyPointsCartTarget.md)
- [AwardLoyaltyPointsGlobalFilterTarget](docs/AwardLoyaltyPointsGlobalFilterTarget.md)
- [AwardLoyaltyPointsSelectorTarget](docs/AwardLoyaltyPointsSelectorTarget.md)
- [AwardLoyaltyPointsTarget](docs/AwardLoyaltyPointsTarget.md)
- [BaseBlock](docs/BaseBlock.md)
- [BaseCampaign](docs/BaseCampaign.md)
- [BaseLoyaltyProgram](docs/BaseLoyaltyProgram.md)
- [BaseNotification](docs/BaseNotification.md)
- [BaseNotificationEntity](docs/BaseNotificationEntity.md)
- [BaseNotificationPolicy](docs/BaseNotificationPolicy.md)
- [BaseNotificationWebhook](docs/BaseNotificationWebhook.md)
- [BaseNotifications](docs/BaseNotifications.md)
- [BaseSamlConnection](docs/BaseSamlConnection.md)
- [BestPriorPrice](docs/BestPriorPrice.md)
- [BestPriorPriceMetadata](docs/BestPriorPriceMetadata.md)
- [BestPriorPriceRequest](docs/BestPriorPriceRequest.md)
- [BestPriorPriceSettings](docs/BestPriorPriceSettings.md)
- [BestPriorTarget](docs/BestPriorTarget.md)
- [BetweenCheckAttributeBlock](docs/BetweenCheckAttributeBlock.md)
- [Binding](docs/Binding.md)
- [Block](docs/Block.md)
- [Blueprint](docs/Blueprint.md)
- [BoostLoyaltyTierEffectProps](docs/BoostLoyaltyTierEffectProps.md)
- [BulkApplicationNotification](docs/BulkApplicationNotification.md)
- [BulkOperationOnCampaigns](docs/BulkOperationOnCampaigns.md)
- [Bundle](docs/Bundle.md)
- [Campaign](docs/Campaign.md)
- [CampaignActivationRequest](docs/CampaignActivationRequest.md)
- [CampaignAnalytics](docs/CampaignAnalytics.md)
- [CampaignBudget](docs/CampaignBudget.md)
- [CampaignCollection](docs/CampaignCollection.md)
- [CampaignCollectionEditedNotification](docs/CampaignCollectionEditedNotification.md)
- [CampaignCollectionEditedNotificationItem](docs/CampaignCollectionEditedNotificationItem.md)
- [CampaignCollectionWithoutPayload](docs/CampaignCollectionWithoutPayload.md)
- [CampaignCopy](docs/CampaignCopy.md)
- [CampaignCreatedNotification](docs/CampaignCreatedNotification.md)
- [CampaignCreatedNotificationItem](docs/CampaignCreatedNotificationItem.md)
- [CampaignDeactivationRequest](docs/CampaignDeactivationRequest.md)
- [CampaignDeletedNotification](docs/CampaignDeletedNotification.md)
- [CampaignDeletedNotificationItem](docs/CampaignDeletedNotificationItem.md)
- [CampaignDetail](docs/CampaignDetail.md)
- [CampaignEditedNotification](docs/CampaignEditedNotification.md)
- [CampaignEditedNotificationItem](docs/CampaignEditedNotificationItem.md)
- [CampaignEligibility](docs/CampaignEligibility.md)
- [CampaignEligibilityDetails](docs/CampaignEligibilityDetails.md)
- [CampaignEligibilityExperiment](docs/CampaignEligibilityExperiment.md)
- [CampaignEligibilityFailureDetails](docs/CampaignEligibilityFailureDetails.md)
- [CampaignEntity](docs/CampaignEntity.md)
- [CampaignEvaluationGroup](docs/CampaignEvaluationGroup.md)
- [CampaignEvaluationPosition](docs/CampaignEvaluationPosition.md)
- [CampaignEvaluationTreeChangedNotification](docs/CampaignEvaluationTreeChangedNotification.md)
- [CampaignEvaluationTreeChangedNotificationData](docs/CampaignEvaluationTreeChangedNotificationData.md)
- [CampaignGroup](docs/CampaignGroup.md)
- [CampaignGroupEntity](docs/CampaignGroupEntity.md)
- [CampaignLogSummary](docs/CampaignLogSummary.md)
- [CampaignLoyaltyProgram](docs/CampaignLoyaltyProgram.md)
- [CampaignNotificationBase](docs/CampaignNotificationBase.md)
- [CampaignNotificationGeneric](docs/CampaignNotificationGeneric.md)
- [CampaignNotificationItemBase](docs/CampaignNotificationItemBase.md)
- [CampaignNotificationPolicy](docs/CampaignNotificationPolicy.md)
- [CampaignReference](docs/CampaignReference.md)
- [CampaignRulesetChangedNotification](docs/CampaignRulesetChangedNotification.md)
- [CampaignRulesetChangedNotificationItem](docs/CampaignRulesetChangedNotificationItem.md)
- [CampaignSearch](docs/CampaignSearch.md)
- [CampaignSet](docs/CampaignSet.md)
- [CampaignSetBranchNode](docs/CampaignSetBranchNode.md)
- [CampaignSetLeafNode](docs/CampaignSetLeafNode.md)
- [CampaignSetNode](docs/CampaignSetNode.md)
- [CampaignStateChangedNotification](docs/CampaignStateChangedNotification.md)
- [CampaignStateChangedNotificationItem](docs/CampaignStateChangedNotificationItem.md)
- [CampaignStoreBudget](docs/CampaignStoreBudget.md)
- [CampaignStoreBudgetLimitConfig](docs/CampaignStoreBudgetLimitConfig.md)
- [CampaignTemplate](docs/CampaignTemplate.md)
- [CampaignTemplateCollection](docs/CampaignTemplateCollection.md)
- [CampaignTemplateCouponReservationSettings](docs/CampaignTemplateCouponReservationSettings.md)
- [CampaignTemplateParams](docs/CampaignTemplateParams.md)
- [CampaignVersions](docs/CampaignVersions.md)
- [CardLedgerPointsEntryIntegrationAPI](docs/CardLedgerPointsEntryIntegrationAPI.md)
- [CardLedgerTransactionLogEntry](docs/CardLedgerTransactionLogEntry.md)
- [CardLedgerTransactionLogEntryIntegrationAPI](docs/CardLedgerTransactionLogEntryIntegrationAPI.md)
- [CartItem](docs/CartItem.md)
- [CartItemFilterTemplate](docs/CartItemFilterTemplate.md)
- [Catalog](docs/Catalog.md)
- [CatalogAction](docs/CatalogAction.md)
- [CatalogActionAdd](docs/CatalogActionAdd.md)
- [CatalogActionAddPriceAdjustment](docs/CatalogActionAddPriceAdjustment.md)
- [CatalogActionFilter](docs/CatalogActionFilter.md)
- [CatalogActionPatch](docs/CatalogActionPatch.md)
- [CatalogActionPatchMany](docs/CatalogActionPatchMany.md)
- [CatalogActionRemove](docs/CatalogActionRemove.md)
- [CatalogActionRemoveMany](docs/CatalogActionRemoveMany.md)
- [CatalogItem](docs/CatalogItem.md)
- [CatalogItemSummary](docs/CatalogItemSummary.md)
- [CatalogRule](docs/CatalogRule.md)
- [CatalogRuleset](docs/CatalogRuleset.md)
- [CatalogSyncRequest](docs/CatalogSyncRequest.md)
- [Change](docs/Change.md)
- [ChangeLoyaltyTierLevelEffectProps](docs/ChangeLoyaltyTierLevelEffectProps.md)
- [ChangeProfilePassword](docs/ChangeProfilePassword.md)
- [CheckAchievementBlock](docs/CheckAchievementBlock.md)
- [CheckAttributeBlock](docs/CheckAttributeBlock.md)
- [CheckAttributeBlockBase](docs/CheckAttributeBlockBase.md)
- [CheckAttributeBlockBase1End](docs/CheckAttributeBlockBase1End.md)
- [CheckAttributeBlockBase1Start](docs/CheckAttributeBlockBase1Start.md)
- [CheckAudienceBlock](docs/CheckAudienceBlock.md)
- [CheckBudgetBlock](docs/CheckBudgetBlock.md)
- [CheckCouponBlock](docs/CheckCouponBlock.md)
- [CheckEventBlock](docs/CheckEventBlock.md)
- [CheckEventBlockBase](docs/CheckEventBlockBase.md)
- [CheckLoyaltyBalanceBlock](docs/CheckLoyaltyBalanceBlock.md)
- [CheckLoyaltyCardBlock](docs/CheckLoyaltyCardBlock.md)
- [CheckReferralBlock](docs/CheckReferralBlock.md)
- [CheckTierBlock](docs/CheckTierBlock.md)
- [CodeGeneratorSettings](docs/CodeGeneratorSettings.md)
- [Collection](docs/Collection.md)
- [CollectionItem](docs/CollectionItem.md)
- [CollectionWithoutPayload](docs/CollectionWithoutPayload.md)
- [ConfirmRisksRequest](docs/ConfirmRisksRequest.md)
- [ConnectedToSessionCheckEventBlock](docs/ConnectedToSessionCheckEventBlock.md)
- [Coupon](docs/Coupon.md)
- [CouponCodeExpiringNotification](docs/CouponCodeExpiringNotification.md)
- [CouponCodeExpiringNotificationData](docs/CouponCodeExpiringNotificationData.md)
- [CouponCodeExpiringNotificationPolicy](docs/CouponCodeExpiringNotificationPolicy.md)
- [CouponCodeExpiringNotificationTrigger](docs/CouponCodeExpiringNotificationTrigger.md)
- [CouponConstraints](docs/CouponConstraints.md)
- [CouponCreatedEffectProps](docs/CouponCreatedEffectProps.md)
- [CouponCreatedNotification](docs/CouponCreatedNotification.md)
- [CouponCreationJob](docs/CouponCreationJob.md)
- [CouponDeletionFilters](docs/CouponDeletionFilters.md)
- [CouponDeletionJob](docs/CouponDeletionJob.md)
- [CouponEligibilityInfo](docs/CouponEligibilityInfo.md)
- [CouponEntity](docs/CouponEntity.md)
- [CouponFailureSummary](docs/CouponFailureSummary.md)
- [CouponLimitConfigs](docs/CouponLimitConfigs.md)
- [CouponRejectionReason](docs/CouponRejectionReason.md)
- [CouponReservation](docs/CouponReservation.md)
- [CouponReservations](docs/CouponReservations.md)
- [CouponSearch](docs/CouponSearch.md)
- [CouponUpdatedDeletedNotification](docs/CouponUpdatedDeletedNotification.md)
- [CouponValue](docs/CouponValue.md)
- [CouponWithApplication](docs/CouponWithApplication.md)
- [CouponWithReservations](docs/CouponWithReservations.md)
- [CouponsDeletedNotification](docs/CouponsDeletedNotification.md)
- [CouponsNotificationPolicy](docs/CouponsNotificationPolicy.md)
- [CouponsUpdatedNotification](docs/CouponsUpdatedNotification.md)
- [CreateAchievement](docs/CreateAchievement.md)
- [CreateAchievementV2](docs/CreateAchievementV2.md)
- [CreateApplicationAPIKey](docs/CreateApplicationAPIKey.md)
- [CreateCouponBlock](docs/CreateCouponBlock.md)
- [CreateCouponBlock1CampaignId](docs/CreateCouponBlock1CampaignId.md)
- [CreateCouponBlock1DiscountLimit](docs/CreateCouponBlock1DiscountLimit.md)
- [CreateCouponBlock1UsageLimit](docs/CreateCouponBlock1UsageLimit.md)
- [CreateCoupons200Response](docs/CreateCoupons200Response.md)
- [CreateMCPKey](docs/CreateMCPKey.md)
- [CreateManagementKey](docs/CreateManagementKey.md)
- [CreateReferralBlock](docs/CreateReferralBlock.md)
- [CreateReferralBlock1CampaignId](docs/CreateReferralBlock1CampaignId.md)
- [CreateReferralBlock1UsageLimit](docs/CreateReferralBlock1UsageLimit.md)
- [CreateReferralsForMultipleAdvocates201Response](docs/CreateReferralsForMultipleAdvocates201Response.md)
- [CreateTemplateCampaign](docs/CreateTemplateCampaign.md)
- [CreateTemplateCampaignResponse](docs/CreateTemplateCampaignResponse.md)
- [CustomEffect](docs/CustomEffect.md)
- [CustomEffectBlockReference](docs/CustomEffectBlockReference.md)
- [CustomEffectProps](docs/CustomEffectProps.md)
- [CustomerAchievement](docs/CustomerAchievement.md)
- [CustomerAchievementHistoryEntry](docs/CustomerAchievementHistoryEntry.md)
- [CustomerActivityReport](docs/CustomerActivityReport.md)
- [CustomerAnalytics](docs/CustomerAnalytics.md)
- [CustomerInventory](docs/CustomerInventory.md)
- [CustomerProfile](docs/CustomerProfile.md)
- [CustomerProfileAudienceRequest](docs/CustomerProfileAudienceRequest.md)
- [CustomerProfileAudienceRequestItem](docs/CustomerProfileAudienceRequestItem.md)
- [CustomerProfileEntity](docs/CustomerProfileEntity.md)
- [CustomerProfileIntegrationRequestV2](docs/CustomerProfileIntegrationRequestV2.md)
- [CustomerProfileIntegrationResponseV2](docs/CustomerProfileIntegrationResponseV2.md)
- [CustomerProfileReward](docs/CustomerProfileReward.md)
- [CustomerProfileSearchQuery](docs/CustomerProfileSearchQuery.md)
- [CustomerProfileUpdateV2Response](docs/CustomerProfileUpdateV2Response.md)
- [CustomerReservation](docs/CustomerReservation.md)
- [CustomerReward](docs/CustomerReward.md)
- [CustomerSession](docs/CustomerSession.md)
- [CustomerSessionV2](docs/CustomerSessionV2.md)
- [DeactivateUserRequest](docs/DeactivateUserRequest.md)
- [DeductLoyaltyPoints](docs/DeductLoyaltyPoints.md)
- [DeductLoyaltyPointsEffectProps](docs/DeductLoyaltyPointsEffectProps.md)
- [DeleteLoyaltyTransactionsRequest](docs/DeleteLoyaltyTransactionsRequest.md)
- [DeleteUserByEmailRequest](docs/DeleteUserByEmailRequest.md)
- [DigitalPass](docs/DigitalPass.md)
- [DigitalPassTemplate](docs/DigitalPassTemplate.md)
- [DigitalPassTemplateId](docs/DigitalPassTemplateId.md)
- [DiscardRisksRequest](docs/DiscardRisksRequest.md)
- [Effect](docs/Effect.md)
- [EffectAcceptCoupon](docs/EffectAcceptCoupon.md)
- [EffectAcceptReferral](docs/EffectAcceptReferral.md)
- [EffectAddFreeItem](docs/EffectAddFreeItem.md)
- [EffectAddLoyaltyPoints](docs/EffectAddLoyaltyPoints.md)
- [EffectAddNegativeLoyaltyPoints](docs/EffectAddNegativeLoyaltyPoints.md)
- [EffectAddToAudience](docs/EffectAddToAudience.md)
- [EffectAwardGiveaway](docs/EffectAwardGiveaway.md)
- [EffectBoostLoyaltyTier](docs/EffectBoostLoyaltyTier.md)
- [EffectCallApi](docs/EffectCallApi.md)
- [EffectChangeLoyaltyTierLevel](docs/EffectChangeLoyaltyTierLevel.md)
- [EffectCouponCreated](docs/EffectCouponCreated.md)
- [EffectCustomEffect](docs/EffectCustomEffect.md)
- [EffectDeductLoyaltyPoints](docs/EffectDeductLoyaltyPoints.md)
- [EffectEntity](docs/EffectEntity.md)
- [EffectError](docs/EffectError.md)
- [EffectExtendLoyaltyPointsExpiryDate](docs/EffectExtendLoyaltyPointsExpiryDate.md)
- [EffectIncreaseAchievementProgress](docs/EffectIncreaseAchievementProgress.md)
- [EffectIncreaseAchievementProgressPerItem](docs/EffectIncreaseAchievementProgressPerItem.md)
- [EffectJoinLoyaltyProgram](docs/EffectJoinLoyaltyProgram.md)
- [EffectOffsetNegativeLoyaltyPoints](docs/EffectOffsetNegativeLoyaltyPoints.md)
- [EffectRedeemReferral](docs/EffectRedeemReferral.md)
- [EffectReferralCreated](docs/EffectReferralCreated.md)
- [EffectRejectCoupon](docs/EffectRejectCoupon.md)
- [EffectRejectReferral](docs/EffectRejectReferral.md)
- [EffectRemoveFromAudience](docs/EffectRemoveFromAudience.md)
- [EffectReserveCoupon](docs/EffectReserveCoupon.md)
- [EffectRollbackAddedLoyaltyPoints](docs/EffectRollbackAddedLoyaltyPoints.md)
- [EffectRollbackCoupon](docs/EffectRollbackCoupon.md)
- [EffectRollbackDeductedLoyaltyPoints](docs/EffectRollbackDeductedLoyaltyPoints.md)
- [EffectRollbackDiscount](docs/EffectRollbackDiscount.md)
- [EffectRollbackIncreasedAchievementProgress](docs/EffectRollbackIncreasedAchievementProgress.md)
- [EffectRollbackIncreasedAchievementProgressPerItem](docs/EffectRollbackIncreasedAchievementProgressPerItem.md)
- [EffectRollbackReferral](docs/EffectRollbackReferral.md)
- [EffectRollbackTierBoost](docs/EffectRollbackTierBoost.md)
- [EffectRollbackUseReward](docs/EffectRollbackUseReward.md)
- [EffectSet](docs/EffectSet.md)
- [EffectSetDiscount](docs/EffectSetDiscount.md)
- [EffectSetDiscountPerAdditionalCost](docs/EffectSetDiscountPerAdditionalCost.md)
- [EffectSetDiscountPerAdditionalCostPerItem](docs/EffectSetDiscountPerAdditionalCostPerItem.md)
- [EffectSetDiscountPerItem](docs/EffectSetDiscountPerItem.md)
- [EffectSetLoyaltyPointsExpiryDate](docs/EffectSetLoyaltyPointsExpiryDate.md)
- [EffectShowBundleMetadata](docs/EffectShowBundleMetadata.md)
- [EffectShowNotification](docs/EffectShowNotification.md)
- [EffectStartAchievementProgress](docs/EffectStartAchievementProgress.md)
- [EffectUnlockReward](docs/EffectUnlockReward.md)
- [EffectUseReward](docs/EffectUseReward.md)
- [EffectWillAwardGiveaway](docs/EffectWillAwardGiveaway.md)
- [EmailEntity](docs/EmailEntity.md)
- [EmbeddedAnalyticsConfiguration](docs/EmbeddedAnalyticsConfiguration.md)
- [EmbeddedAnalyticsConfigurationDashboards](docs/EmbeddedAnalyticsConfigurationDashboards.md)
- [EmbeddedAnalyticsToken](docs/EmbeddedAnalyticsToken.md)
- [EmbeddedDashboardConfiguration](docs/EmbeddedDashboardConfiguration.md)
- [Endpoint](docs/Endpoint.md)
- [Entity](docs/Entity.md)
- [EntityWithTalangVisibleID](docs/EntityWithTalangVisibleID.md)
- [Environment](docs/Environment.md)
- [ErrorEffectProps](docs/ErrorEffectProps.md)
- [ErrorResponse](docs/ErrorResponse.md)
- [ErrorResponseWithStatus](docs/ErrorResponseWithStatus.md)
- [ErrorSource](docs/ErrorSource.md)
- [EvaluableCampaignIds](docs/EvaluableCampaignIds.md)
- [Event](docs/Event.md)
- [EventAttributesEntity](docs/EventAttributesEntity.md)
- [EventType](docs/EventType.md)
- [EventV2](docs/EventV2.md)
- [EventV3](docs/EventV3.md)
- [EventV3Connections](docs/EventV3Connections.md)
- [EventV3Entity](docs/EventV3Entity.md)
- [EventV3ReferralEntity](docs/EventV3ReferralEntity.md)
- [EventV3RequestEntity](docs/EventV3RequestEntity.md)
- [ExcludePriceObservationsRequest](docs/ExcludePriceObservationsRequest.md)
- [Experiment](docs/Experiment.md)
- [ExperimentBlueprint](docs/ExperimentBlueprint.md)
- [ExperimentBlueprintVariant](docs/ExperimentBlueprintVariant.md)
- [ExperimentCampaignCopy](docs/ExperimentCampaignCopy.md)
- [ExperimentConfidenceTimeline](docs/ExperimentConfidenceTimeline.md)
- [ExperimentConfidenceTimelineDataPoint](docs/ExperimentConfidenceTimelineDataPoint.md)
- [ExperimentCopy](docs/ExperimentCopy.md)
- [ExperimentCopyExperiment](docs/ExperimentCopyExperiment.md)
- [ExperimentListResults](docs/ExperimentListResults.md)
- [ExperimentListResultsRequest](docs/ExperimentListResultsRequest.md)
- [ExperimentResult](docs/ExperimentResult.md)
- [ExperimentResults](docs/ExperimentResults.md)
- [ExperimentSegmentInsight](docs/ExperimentSegmentInsight.md)
- [ExperimentSegmentInsightMetric](docs/ExperimentSegmentInsightMetric.md)
- [ExperimentSegmentInsightVariant](docs/ExperimentSegmentInsightVariant.md)
- [ExperimentSegmentInsights](docs/ExperimentSegmentInsights.md)
- [ExperimentVariant](docs/ExperimentVariant.md)
- [ExperimentVariantAllocation](docs/ExperimentVariantAllocation.md)
- [ExperimentVariantConfidence](docs/ExperimentVariantConfidence.md)
- [ExperimentVariantResult](docs/ExperimentVariantResult.md)
- [ExperimentVariantResultConfidence](docs/ExperimentVariantResultConfidence.md)
- [ExperimentVerdict](docs/ExperimentVerdict.md)
- [ExperimentVerdictResponse](docs/ExperimentVerdictResponse.md)
- [ExpiringCardPointsData](docs/ExpiringCardPointsData.md)
- [ExpiringPointsData](docs/ExpiringPointsData.md)
- [Export](docs/Export.md)
- [ExportJob](docs/ExportJob.md)
- [ExportJobDestination](docs/ExportJobDestination.md)
- [ExportJobDestinationCompression](docs/ExportJobDestinationCompression.md)
- [ExportJobDestinationFile](docs/ExportJobDestinationFile.md)
- [ExportJobDestinationGCS](docs/ExportJobDestinationGCS.md)
- [ExportJobDestinationS3](docs/ExportJobDestinationS3.md)
- [ExportJobLog](docs/ExportJobLog.md)
- [ExportJobLogResult](docs/ExportJobLogResult.md)
- [ExportJobStatus](docs/ExportJobStatus.md)
- [ExportJobType](docs/ExportJobType.md)
- [ExtendLoyaltyPointsExpiryDateEffectProps](docs/ExtendLoyaltyPointsExpiryDateEffectProps.md)
- [ExtendedCoupon](docs/ExtendedCoupon.md)
- [FeatureFlag](docs/FeatureFlag.md)
- [FeatureFlagUpdate](docs/FeatureFlagUpdate.md)
- [FeaturesFeed](docs/FeaturesFeed.md)
- [FilterAndMapValuesSelectorStep](docs/FilterAndMapValuesSelectorStep.md)
- [FilterSelectorStep](docs/FilterSelectorStep.md)
- [FuncArgDef](docs/FuncArgDef.md)
- [FunctionDef](docs/FunctionDef.md)
- [GenerateAuditLogSummary](docs/GenerateAuditLogSummary.md)
- [GenerateCampaignDescription](docs/GenerateCampaignDescription.md)
- [GenerateCampaignSummary](docs/GenerateCampaignSummary.md)
- [GenerateCampaignTags](docs/GenerateCampaignTags.md)
- [GenerateCouponFailureDetailedSummary](docs/GenerateCouponFailureDetailedSummary.md)
- [GenerateCouponFailureSummary](docs/GenerateCouponFailureSummary.md)
- [GenerateCouponRejections200Response](docs/GenerateCouponRejections200Response.md)
- [GenerateItemFilterDescription](docs/GenerateItemFilterDescription.md)
- [GenerateLoyaltyCard](docs/GenerateLoyaltyCard.md)
- [GenerateRuleTitle](docs/GenerateRuleTitle.md)
- [GenerateRuleTitleRule](docs/GenerateRuleTitleRule.md)
- [GenerateUserSessionSummary](docs/GenerateUserSessionSummary.md)
- [GeoJSONGeometry](docs/GeoJSONGeometry.md)
- [GeoJSONGeometryCollection](docs/GeoJSONGeometryCollection.md)
- [GeoJSONMultiPolygon](docs/GeoJSONMultiPolygon.md)
- [GeoJSONPoint](docs/GeoJSONPoint.md)
- [GeoJSONPolygon](docs/GeoJSONPolygon.md)
- [GetAccessLogsWithoutTotalCount200Response](docs/GetAccessLogsWithoutTotalCount200Response.md)
- [GetAdditionalCosts200Response](docs/GetAdditionalCosts200Response.md)
- [GetApplicationCustomerFriends200Response](docs/GetApplicationCustomerFriends200Response.md)
- [GetApplicationCustomers200Response](docs/GetApplicationCustomers200Response.md)
- [GetApplicationCustomersByAttributes200Response](docs/GetApplicationCustomersByAttributes200Response.md)
- [GetApplicationEventTypes200Response](docs/GetApplicationEventTypes200Response.md)
- [GetApplicationEventsWithoutTotalCount200Response](docs/GetApplicationEventsWithoutTotalCount200Response.md)
- [GetApplicationSessions200Response](docs/GetApplicationSessions200Response.md)
- [GetApplicationSessionsByCustomerAttributes200Response](docs/GetApplicationSessionsByCustomerAttributes200Response.md)
- [GetApplications200Response](docs/GetApplications200Response.md)
- [GetAttributes200Response](docs/GetAttributes200Response.md)
- [GetAudienceMemberships200Response](docs/GetAudienceMemberships200Response.md)
- [GetAudiences200Response](docs/GetAudiences200Response.md)
- [GetAudiencesAnalytics200Response](docs/GetAudiencesAnalytics200Response.md)
- [GetCampaignAnalytics200Response](docs/GetCampaignAnalytics200Response.md)
- [GetCampaignGroups200Response](docs/GetCampaignGroups200Response.md)
- [GetCampaignTemplates200Response](docs/GetCampaignTemplates200Response.md)
- [GetCampaigns200Response](docs/GetCampaigns200Response.md)
- [GetChanges200Response](docs/GetChanges200Response.md)
- [GetCollectionItems200Response](docs/GetCollectionItems200Response.md)
- [GetCouponsWithoutTotalCount200Response](docs/GetCouponsWithoutTotalCount200Response.md)
- [GetCustomerAchievementHistory200Response](docs/GetCustomerAchievementHistory200Response.md)
- [GetCustomerAchievements200Response](docs/GetCustomerAchievements200Response.md)
- [GetCustomerActivityReportsWithoutTotalCount200Response](docs/GetCustomerActivityReportsWithoutTotalCount200Response.md)
- [GetCustomerProfileAchievementProgress200Response](docs/GetCustomerProfileAchievementProgress200Response.md)
- [GetCustomerProfiles200Response](docs/GetCustomerProfiles200Response.md)
- [GetCustomerRewards200Response](docs/GetCustomerRewards200Response.md)
- [GetCustomersByAttributes200Response](docs/GetCustomersByAttributes200Response.md)
- [GetDashboardStatistics200Response](docs/GetDashboardStatistics200Response.md)
- [GetEventTypes200Response](docs/GetEventTypes200Response.md)
- [GetExports200Response](docs/GetExports200Response.md)
- [GetIntegrationCouponRequest](docs/GetIntegrationCouponRequest.md)
- [GetLoyaltyCardPoints200Response](docs/GetLoyaltyCardPoints200Response.md)
- [GetLoyaltyCardTransactionLogs200Response](docs/GetLoyaltyCardTransactionLogs200Response.md)
- [GetLoyaltyCardTransactions200Response](docs/GetLoyaltyCardTransactions200Response.md)
- [GetLoyaltyCards200Response](docs/GetLoyaltyCards200Response.md)
- [GetLoyaltyProgramProfileLedgerTransactions200Response](docs/GetLoyaltyProgramProfileLedgerTransactions200Response.md)
- [GetLoyaltyProgramProfilePoints200Response](docs/GetLoyaltyProgramProfilePoints200Response.md)
- [GetLoyaltyProgramProfileTransactions200Response](docs/GetLoyaltyProgramProfileTransactions200Response.md)
- [GetLoyaltyProgramTransactions200Response](docs/GetLoyaltyProgramTransactions200Response.md)
- [GetLoyaltyPrograms200Response](docs/GetLoyaltyPrograms200Response.md)
- [GetReferralsWithoutTotalCount200Response](docs/GetReferralsWithoutTotalCount200Response.md)
- [GetReservedCustomers200Response](docs/GetReservedCustomers200Response.md)
- [GetRulesets200Response](docs/GetRulesets200Response.md)
- [GetUsers200Response](docs/GetUsers200Response.md)
- [GetWebhooks200Response](docs/GetWebhooks200Response.md)
- [Giveaway](docs/Giveaway.md)
- [GiveawayPoolBlockReference](docs/GiveawayPoolBlockReference.md)
- [GiveawayPoolNotification](docs/GiveawayPoolNotification.md)
- [GiveawayPoolNotificationData](docs/GiveawayPoolNotificationData.md)
- [GiveawaysPool](docs/GiveawaysPool.md)
- [GroupBlock](docs/GroupBlock.md)
- [HiddenConditionsEffects](docs/HiddenConditionsEffects.md)
- [History](docs/History.md)
- [IdentifiableEntity](docs/IdentifiableEntity.md)
- [Import](docs/Import.md)
- [ImportEntity](docs/ImportEntity.md)
- [IncreaseAchievementProgressEffectProps](docs/IncreaseAchievementProgressEffectProps.md)
- [IncreaseAchievementProgressPerItemEffectProps](docs/IncreaseAchievementProgressPerItemEffectProps.md)
- [InfluencingCampaignDetails](docs/InfluencingCampaignDetails.md)
- [IntegrationCampaign](docs/IntegrationCampaign.md)
- [IntegrationCampaignBase](docs/IntegrationCampaignBase.md)
- [IntegrationCoupon](docs/IntegrationCoupon.md)
- [IntegrationCustomerProfileAudienceRequest](docs/IntegrationCustomerProfileAudienceRequest.md)
- [IntegrationCustomerProfileAudienceRequestItem](docs/IntegrationCustomerProfileAudienceRequestItem.md)
- [IntegrationCustomerSessionResponse](docs/IntegrationCustomerSessionResponse.md)
- [IntegrationEntity](docs/IntegrationEntity.md)
- [IntegrationEvent](docs/IntegrationEvent.md)
- [IntegrationEventV2Request](docs/IntegrationEventV2Request.md)
- [IntegrationEventV2Response](docs/IntegrationEventV2Response.md)
- [IntegrationEventV3Request](docs/IntegrationEventV3Request.md)
- [IntegrationEventV3Response](docs/IntegrationEventV3Response.md)
- [IntegrationGetAllCampaigns200Response](docs/IntegrationGetAllCampaigns200Response.md)
- [IntegrationHubConfig](docs/IntegrationHubConfig.md)
- [IntegrationHubEventPayloadCouponBasedNotifications](docs/IntegrationHubEventPayloadCouponBasedNotifications.md)
- [IntegrationHubEventPayloadCouponBasedNotificationsLimits](docs/IntegrationHubEventPayloadCouponBasedNotificationsLimits.md)
- [IntegrationHubEventPayloadLoyaltyProfileBasedPointsChangedNotification](docs/IntegrationHubEventPayloadLoyaltyProfileBasedPointsChangedNotification.md)
- [IntegrationHubEventPayloadLoyaltyProfileBasedPointsChangedNotificationAction](docs/IntegrationHubEventPayloadLoyaltyProfileBasedPointsChangedNotificationAction.md)
- [IntegrationHubEventPayloadLoyaltyProfileBasedTierDowngradeNotification](docs/IntegrationHubEventPayloadLoyaltyProfileBasedTierDowngradeNotification.md)
- [IntegrationHubEventPayloadLoyaltyProfileBasedTierUpgradeNotification](docs/IntegrationHubEventPayloadLoyaltyProfileBasedTierUpgradeNotification.md)
- [IntegrationHubEventRecord](docs/IntegrationHubEventRecord.md)
- [IntegrationHubEventStatusUpdate](docs/IntegrationHubEventStatusUpdate.md)
- [IntegrationHubEventType](docs/IntegrationHubEventType.md)
- [IntegrationHubExpiringPointsJobParams](docs/IntegrationHubExpiringPointsJobParams.md)
- [IntegrationHubFlow](docs/IntegrationHubFlow.md)
- [IntegrationHubFlowConfig](docs/IntegrationHubFlowConfig.md)
- [IntegrationHubFlowConfigResponse](docs/IntegrationHubFlowConfigResponse.md)
- [IntegrationHubFlowResponse](docs/IntegrationHubFlowResponse.md)
- [IntegrationHubFlowWithConfig](docs/IntegrationHubFlowWithConfig.md)
- [IntegrationHubInstance](docs/IntegrationHubInstance.md)
- [IntegrationHubJobCreated](docs/IntegrationHubJobCreated.md)
- [IntegrationHubJobStatus](docs/IntegrationHubJobStatus.md)
- [IntegrationHubMarketplaceConfigPage](docs/IntegrationHubMarketplaceConfigPage.md)
- [IntegrationHubMarketplaceConfigPageElement](docs/IntegrationHubMarketplaceConfigPageElement.md)
- [IntegrationHubMarketplaceConfigVariable](docs/IntegrationHubMarketplaceConfigVariable.md)
- [IntegrationHubMarketplaceConfigVariableValue](docs/IntegrationHubMarketplaceConfigVariableValue.md)
- [IntegrationHubMarketplaceConfiguration](docs/IntegrationHubMarketplaceConfiguration.md)
- [IntegrationHubMarketplaceConnection](docs/IntegrationHubMarketplaceConnection.md)
- [IntegrationHubMarketplaceConnectionInput](docs/IntegrationHubMarketplaceConnectionInput.md)
- [IntegrationHubMarketplaceConnectionStatus](docs/IntegrationHubMarketplaceConnectionStatus.md)
- [IntegrationHubMarketplaceContent](docs/IntegrationHubMarketplaceContent.md)
- [IntegrationHubMarketplaceCustomerConnection](docs/IntegrationHubMarketplaceCustomerConnection.md)
- [IntegrationHubMarketplaceInput](docs/IntegrationHubMarketplaceInput.md)
- [IntegrationHubMarketplaceInstance](docs/IntegrationHubMarketplaceInstance.md)
- [IntegrationHubMarketplaceIntegration](docs/IntegrationHubMarketplaceIntegration.md)
- [IntegrationHubPaginatedEventPayload](docs/IntegrationHubPaginatedEventPayload.md)
- [IntegrationHubPaginatedEventPayloadDataInner](docs/IntegrationHubPaginatedEventPayloadDataInner.md)
- [IntegrationProfileEntity](docs/IntegrationProfileEntity.md)
- [IntegrationProfileEntityV3](docs/IntegrationProfileEntityV3.md)
- [IntegrationRequest](docs/IntegrationRequest.md)
- [IntegrationResponse](docs/IntegrationResponse.md)
- [IntegrationRewardsCatalog200Response](docs/IntegrationRewardsCatalog200Response.md)
- [IntegrationRewardsCatalog200ResponseCatalog](docs/IntegrationRewardsCatalog200ResponseCatalog.md)
- [IntegrationState](docs/IntegrationState.md)
- [IntegrationStateV2](docs/IntegrationStateV2.md)
- [IntegrationStoreEntity](docs/IntegrationStoreEntity.md)
- [IntegrationUnlockRewardRequest](docs/IntegrationUnlockRewardRequest.md)
- [IntegrationUnlockRewardResponse](docs/IntegrationUnlockRewardResponse.md)
- [InventoryCoupon](docs/InventoryCoupon.md)
- [InventoryReferral](docs/InventoryReferral.md)
- [ItemAttribute](docs/ItemAttribute.md)
- [JoinLoyaltyProgramEffectProps](docs/JoinLoyaltyProgramEffectProps.md)
- [LabelTarget](docs/LabelTarget.md)
- [LabelTargetAudience](docs/LabelTargetAudience.md)
- [LabelTargetNone](docs/LabelTargetNone.md)
- [LedgerEntry](docs/LedgerEntry.md)
- [LedgerInfo](docs/LedgerInfo.md)
- [LedgerPointsEntryIntegrationAPI](docs/LedgerPointsEntryIntegrationAPI.md)
- [LedgerTransactionLogEntryIntegrationAPI](docs/LedgerTransactionLogEntryIntegrationAPI.md)
- [LedgerTransactionLogEntryManagementAPI](docs/LedgerTransactionLogEntryManagementAPI.md)
- [LibraryAttribute](docs/LibraryAttribute.md)
- [LimitConfig](docs/LimitConfig.md)
- [LimitCounter](docs/LimitCounter.md)
- [ListAccountCollections200Response](docs/ListAccountCollections200Response.md)
- [ListAchievements200Response](docs/ListAchievements200Response.md)
- [ListAchievementsV2200Response](docs/ListAchievementsV2200Response.md)
- [ListAllRolesV2200Response](docs/ListAllRolesV2200Response.md)
- [ListApplicationCartItemFilters200Response](docs/ListApplicationCartItemFilters200Response.md)
- [ListCampaignStoreBudgetLimits200Response](docs/ListCampaignStoreBudgetLimits200Response.md)
- [ListCampaignStoreBudgets](docs/ListCampaignStoreBudgets.md)
- [ListCampaignStoreBudgetsStore](docs/ListCampaignStoreBudgetsStore.md)
- [ListCatalogItems200Response](docs/ListCatalogItems200Response.md)
- [ListCheckAttributeBlock](docs/ListCheckAttributeBlock.md)
- [ListExperiments200Response](docs/ListExperiments200Response.md)
- [ListExportJobLogs](docs/ListExportJobLogs.md)
- [ListExportJobs](docs/ListExportJobs.md)
- [ListGiveawaysPool200Response](docs/ListGiveawaysPool200Response.md)
- [ListStores200Response](docs/ListStores200Response.md)
- [ListWithCountCheckAttributeBlock](docs/ListWithCountCheckAttributeBlock.md)
- [LocationCheckAttributeBlock](docs/LocationCheckAttributeBlock.md)
- [LocationCheckAttributeBlock1Values](docs/LocationCheckAttributeBlock1Values.md)
- [LocationCheckAttributeBlock1ValuesOneOfInner](docs/LocationCheckAttributeBlock1ValuesOneOfInner.md)
- [LoginParams](docs/LoginParams.md)
- [Loyalty](docs/Loyalty.md)
- [LoyaltyAddedDeductedPointsBalancesNotification](docs/LoyaltyAddedDeductedPointsBalancesNotification.md)
- [LoyaltyAddedDeductedPointsBalancesNotificationPolicy](docs/LoyaltyAddedDeductedPointsBalancesNotificationPolicy.md)
- [LoyaltyBalance](docs/LoyaltyBalance.md)
- [LoyaltyBalanceWithTier](docs/LoyaltyBalanceWithTier.md)
- [LoyaltyBalances](docs/LoyaltyBalances.md)
- [LoyaltyBalancesWithTiers](docs/LoyaltyBalancesWithTiers.md)
- [LoyaltyCard](docs/LoyaltyCard.md)
- [LoyaltyCardAddedDeductedPointsBalancesNotification](docs/LoyaltyCardAddedDeductedPointsBalancesNotification.md)
- [LoyaltyCardAddedDeductedPointsBalancesNotificationPolicy](docs/LoyaltyCardAddedDeductedPointsBalancesNotificationPolicy.md)
- [LoyaltyCardBalances](docs/LoyaltyCardBalances.md)
- [LoyaltyCardBatch](docs/LoyaltyCardBatch.md)
- [LoyaltyCardBatchResponse](docs/LoyaltyCardBatchResponse.md)
- [LoyaltyCardPointsAddedDeductedNotification](docs/LoyaltyCardPointsAddedDeductedNotification.md)
- [LoyaltyCardPointsAddedDeductedNotificationPolicy](docs/LoyaltyCardPointsAddedDeductedNotificationPolicy.md)
- [LoyaltyCardPointsExpiringNotification](docs/LoyaltyCardPointsExpiringNotification.md)
- [LoyaltyCardPointsExpiringNotificationPolicy](docs/LoyaltyCardPointsExpiringNotificationPolicy.md)
- [LoyaltyCardPointsExpiringNotificationTrigger](docs/LoyaltyCardPointsExpiringNotificationTrigger.md)
- [LoyaltyCardProfileRegistration](docs/LoyaltyCardProfileRegistration.md)
- [LoyaltyCardRegistration](docs/LoyaltyCardRegistration.md)
- [LoyaltyDashboardData](docs/LoyaltyDashboardData.md)
- [LoyaltyDashboardPointsBreakdown](docs/LoyaltyDashboardPointsBreakdown.md)
- [LoyaltyLedger](docs/LoyaltyLedger.md)
- [LoyaltyLedgerEntry](docs/LoyaltyLedgerEntry.md)
- [LoyaltyLedgerEntryExpiryDateChange](docs/LoyaltyLedgerEntryExpiryDateChange.md)
- [LoyaltyLedgerEntryFlags](docs/LoyaltyLedgerEntryFlags.md)
- [LoyaltyLedgerTransactions](docs/LoyaltyLedgerTransactions.md)
- [LoyaltyMembership](docs/LoyaltyMembership.md)
- [LoyaltyPointsAddedDeductedNotification](docs/LoyaltyPointsAddedDeductedNotification.md)
- [LoyaltyPointsAddedDeductedNotificationPolicy](docs/LoyaltyPointsAddedDeductedNotificationPolicy.md)
- [LoyaltyPointsExpiringNotification](docs/LoyaltyPointsExpiringNotification.md)
- [LoyaltyPointsExpiringNotificationPolicy](docs/LoyaltyPointsExpiringNotificationPolicy.md)
- [LoyaltyPointsExpiringNotificationTrigger](docs/LoyaltyPointsExpiringNotificationTrigger.md)
- [LoyaltyPointsPendingToActiveNotification](docs/LoyaltyPointsPendingToActiveNotification.md)
- [LoyaltyPointsPendingToActiveNotificationPolicy](docs/LoyaltyPointsPendingToActiveNotificationPolicy.md)
- [LoyaltyProgram](docs/LoyaltyProgram.md)
- [LoyaltyProgramBalance](docs/LoyaltyProgramBalance.md)
- [LoyaltyProgramBlockReference](docs/LoyaltyProgramBlockReference.md)
- [LoyaltyProgramEntity](docs/LoyaltyProgramEntity.md)
- [LoyaltyProgramLedgers](docs/LoyaltyProgramLedgers.md)
- [LoyaltyProgramTransaction](docs/LoyaltyProgramTransaction.md)
- [LoyaltySubLedger](docs/LoyaltySubLedger.md)
- [LoyaltyTier](docs/LoyaltyTier.md)
- [LoyaltyTransactionReference](docs/LoyaltyTransactionReference.md)
- [MCPCompleteOAuthSession](docs/MCPCompleteOAuthSession.md)
- [MCPKey](docs/MCPKey.md)
- [MCPOAuthClient](docs/MCPOAuthClient.md)
- [MCPOAuthCompleteResult](docs/MCPOAuthCompleteResult.md)
- [MCPOAuthProtectedResource](docs/MCPOAuthProtectedResource.md)
- [MCPOAuthServerMetadata](docs/MCPOAuthServerMetadata.md)
- [MCPOAuthSessionInfo](docs/MCPOAuthSessionInfo.md)
- [MCPOAuthStaticClient](docs/MCPOAuthStaticClient.md)
- [MCPOAuthStaticClientWithSecret](docs/MCPOAuthStaticClientWithSecret.md)
- [MCPOAuthToken](docs/MCPOAuthToken.md)
- [MCPOAuthTokenError](docs/MCPOAuthTokenError.md)
- [MCPOAuthTokenRequest](docs/MCPOAuthTokenRequest.md)
- [ManagementKey](docs/ManagementKey.md)
- [ManagerConfig](docs/ManagerConfig.md)
- [MapSelectorStep](docs/MapSelectorStep.md)
- [MaskedTime](docs/MaskedTime.md)
- [MessageLogEntries](docs/MessageLogEntries.md)
- [MessageLogEntry](docs/MessageLogEntry.md)
- [MessageLogRequest](docs/MessageLogRequest.md)
- [MessageLogResponse](docs/MessageLogResponse.md)
- [MessageTest](docs/MessageTest.md)
- [Meta](docs/Meta.md)
- [MultiApplicationEntity](docs/MultiApplicationEntity.md)
- [MultipleAttribute](docs/MultipleAttribute.md)
- [MultipleAudiences](docs/MultipleAudiences.md)
- [MultipleAudiencesItem](docs/MultipleAudiencesItem.md)
- [MultipleCustomerProfileIntegrationRequest](docs/MultipleCustomerProfileIntegrationRequest.md)
- [MultipleCustomerProfileIntegrationRequestItem](docs/MultipleCustomerProfileIntegrationRequestItem.md)
- [MultipleCustomerProfileIntegrationResponseV2](docs/MultipleCustomerProfileIntegrationResponseV2.md)
- [MultipleNewAttribute](docs/MultipleNewAttribute.md)
- [MultipleNewAudiences](docs/MultipleNewAudiences.md)
- [MutableEntity](docs/MutableEntity.md)
- [NewAccount](docs/NewAccount.md)
- [NewAccountSignUp](docs/NewAccountSignUp.md)
- [NewAdditionalCost](docs/NewAdditionalCost.md)
- [NewAppWideCouponDeletionJob](docs/NewAppWideCouponDeletionJob.md)
- [NewApplication](docs/NewApplication.md)
- [NewApplicationAPIKey](docs/NewApplicationAPIKey.md)
- [NewApplicationCIF](docs/NewApplicationCIF.md)
- [NewApplicationCIFExpression](docs/NewApplicationCIFExpression.md)
- [NewAttribute](docs/NewAttribute.md)
- [NewAudience](docs/NewAudience.md)
- [NewBaseNotification](docs/NewBaseNotification.md)
- [NewBlueprint](docs/NewBlueprint.md)
- [NewCampaign](docs/NewCampaign.md)
- [NewCampaignCollection](docs/NewCampaignCollection.md)
- [NewCampaignEvaluationGroup](docs/NewCampaignEvaluationGroup.md)
- [NewCampaignGroup](docs/NewCampaignGroup.md)
- [NewCampaignSet](docs/NewCampaignSet.md)
- [NewCampaignStoreBudget](docs/NewCampaignStoreBudget.md)
- [NewCampaignStoreBudgetStoreLimit](docs/NewCampaignStoreBudgetStoreLimit.md)
- [NewCampaignTemplate](docs/NewCampaignTemplate.md)
- [NewCatalog](docs/NewCatalog.md)
- [NewCollection](docs/NewCollection.md)
- [NewCouponCreationJob](docs/NewCouponCreationJob.md)
- [NewCouponDeletionJob](docs/NewCouponDeletionJob.md)
- [NewCoupons](docs/NewCoupons.md)
- [NewCouponsForMultipleRecipients](docs/NewCouponsForMultipleRecipients.md)
- [NewCustomEffect](docs/NewCustomEffect.md)
- [NewCustomerProfile](docs/NewCustomerProfile.md)
- [NewCustomerSession](docs/NewCustomerSession.md)
- [NewCustomerSessionV2](docs/NewCustomerSessionV2.md)
- [NewDigitalPass](docs/NewDigitalPass.md)
- [NewDigitalPassTemplate](docs/NewDigitalPassTemplate.md)
- [NewEvent](docs/NewEvent.md)
- [NewEventType](docs/NewEventType.md)
- [NewEventV3Entity](docs/NewEventV3Entity.md)
- [NewExperiment](docs/NewExperiment.md)
- [NewExperimentBlueprint](docs/NewExperimentBlueprint.md)
- [NewExperimentVariant](docs/NewExperimentVariant.md)
- [NewExperimentVariantArray](docs/NewExperimentVariantArray.md)
- [NewExportJob](docs/NewExportJob.md)
- [NewExternalInvitation](docs/NewExternalInvitation.md)
- [NewGiveawaysPool](docs/NewGiveawaysPool.md)
- [NewIntegrationHubCoupons](docs/NewIntegrationHubCoupons.md)
- [NewIntegrationHubJob](docs/NewIntegrationHubJob.md)
- [NewIntegrationHubMarketplaceCustomerConnection](docs/NewIntegrationHubMarketplaceCustomerConnection.md)
- [NewIntegrationHubMarketplaceInstance](docs/NewIntegrationHubMarketplaceInstance.md)
- [NewInternalAudience](docs/NewInternalAudience.md)
- [NewInvitation](docs/NewInvitation.md)
- [NewInviteEmail](docs/NewInviteEmail.md)
- [NewLoyaltyProgram](docs/NewLoyaltyProgram.md)
- [NewLoyaltyTier](docs/NewLoyaltyTier.md)
- [NewMCPKey](docs/NewMCPKey.md)
- [NewMCPOAuthClient](docs/NewMCPOAuthClient.md)
- [NewMCPOAuthStaticClient](docs/NewMCPOAuthStaticClient.md)
- [NewManagementKey](docs/NewManagementKey.md)
- [NewMessageTest](docs/NewMessageTest.md)
- [NewMultipleAudiencesItem](docs/NewMultipleAudiencesItem.md)
- [NewNotificationWebhook](docs/NewNotificationWebhook.md)
- [NewOutgoingIntegrationWebhook](docs/NewOutgoingIntegrationWebhook.md)
- [NewPassword](docs/NewPassword.md)
- [NewPasswordEmail](docs/NewPasswordEmail.md)
- [NewPicklist](docs/NewPicklist.md)
- [NewPriceAdjustment](docs/NewPriceAdjustment.md)
- [NewPriceType](docs/NewPriceType.md)
- [NewReferral](docs/NewReferral.md)
- [NewReferralsForMultipleAdvocates](docs/NewReferralsForMultipleAdvocates.md)
- [NewReturn](docs/NewReturn.md)
- [NewRevisionVersion](docs/NewRevisionVersion.md)
- [NewReward](docs/NewReward.md)
- [NewRewardBudget](docs/NewRewardBudget.md)
- [NewRiskNotification](docs/NewRiskNotification.md)
- [NewRole](docs/NewRole.md)
- [NewRoleV2](docs/NewRoleV2.md)
- [NewRuleset](docs/NewRuleset.md)
- [NewSamlConnection](docs/NewSamlConnection.md)
- [NewSecondaryDeployment](docs/NewSecondaryDeployment.md)
- [NewStore](docs/NewStore.md)
- [NewTemplateDef](docs/NewTemplateDef.md)
- [NewUser](docs/NewUser.md)
- [NewWebhook](docs/NewWebhook.md)
- [Notification](docs/Notification.md)
- [NotificationActivation](docs/NotificationActivation.md)
- [NotificationListItem](docs/NotificationListItem.md)
- [OfTypeCheckEventBlock](docs/OfTypeCheckEventBlock.md)
- [OktaEvent](docs/OktaEvent.md)
- [OktaEventPayload](docs/OktaEventPayload.md)
- [OktaEventPayloadData](docs/OktaEventPayloadData.md)
- [OktaEventTarget](docs/OktaEventTarget.md)
- [OneTimeCode](docs/OneTimeCode.md)
- [OutboundLog](docs/OutboundLog.md)
- [OutboundLogBase](docs/OutboundLogBase.md)
- [OutboundLogRequest](docs/OutboundLogRequest.md)
- [OutboundLogResponse](docs/OutboundLogResponse.md)
- [OutboundLogStreamCursor](docs/OutboundLogStreamCursor.md)
- [OutboundLogStreamCursorEntry](docs/OutboundLogStreamCursorEntry.md)
- [OutboundLogStreamEntry](docs/OutboundLogStreamEntry.md)
- [OutboundLogStreamEntryType](docs/OutboundLogStreamEntryType.md)
- [OutboundLogStreamError](docs/OutboundLogStreamError.md)
- [OutboundLogStreamErrorEntry](docs/OutboundLogStreamErrorEntry.md)
- [OutboundLogStreamLogEntry](docs/OutboundLogStreamLogEntry.md)
- [OutboundLogs](docs/OutboundLogs.md)
- [OutboundLogsDataInner](docs/OutboundLogsDataInner.md)
- [OutboundLogsFormat](docs/OutboundLogsFormat.md)
- [OutboundMessage](docs/OutboundMessage.md)
- [OutboundMessageResponse](docs/OutboundMessageResponse.md)
- [OutboundMessages](docs/OutboundMessages.md)
- [OutgoingIntegrationBrazePolicy](docs/OutgoingIntegrationBrazePolicy.md)
- [OutgoingIntegrationCleverTapPolicy](docs/OutgoingIntegrationCleverTapPolicy.md)
- [OutgoingIntegrationConfiguration](docs/OutgoingIntegrationConfiguration.md)
- [OutgoingIntegrationConfigurationPolicy](docs/OutgoingIntegrationConfigurationPolicy.md)
- [OutgoingIntegrationIterablePolicy](docs/OutgoingIntegrationIterablePolicy.md)
- [OutgoingIntegrationMoEngagePolicy](docs/OutgoingIntegrationMoEngagePolicy.md)
- [OutgoingIntegrationTemplate](docs/OutgoingIntegrationTemplate.md)
- [OutgoingIntegrationTemplateWithConfigurationDetails](docs/OutgoingIntegrationTemplateWithConfigurationDetails.md)
- [OutgoingIntegrationTemplates](docs/OutgoingIntegrationTemplates.md)
- [OutgoingIntegrationType](docs/OutgoingIntegrationType.md)
- [OutgoingIntegrationTypes](docs/OutgoingIntegrationTypes.md)
- [PassthroughBlock](docs/PassthroughBlock.md)
- [PatchItemCatalogAction](docs/PatchItemCatalogAction.md)
- [PatchManyItemsCatalogAction](docs/PatchManyItemsCatalogAction.md)
- [PendingActivePointsData](docs/PendingActivePointsData.md)
- [Picklist](docs/Picklist.md)
- [PlaceholderDetails](docs/PlaceholderDetails.md)
- [PriceDetail](docs/PriceDetail.md)
- [PriceHistoryRequest](docs/PriceHistoryRequest.md)
- [PriceHistoryResponse](docs/PriceHistoryResponse.md)
- [PriceType](docs/PriceType.md)
- [PriceTypeReferenceDetail](docs/PriceTypeReferenceDetail.md)
- [PriceTypeReferences](docs/PriceTypeReferences.md)
- [Product](docs/Product.md)
- [ProductSearchMatch](docs/ProductSearchMatch.md)
- [ProductUnitAnalytics](docs/ProductUnitAnalytics.md)
- [ProductUnitAnalyticsDataPoint](docs/ProductUnitAnalyticsDataPoint.md)
- [ProductUnitAnalyticsTotals](docs/ProductUnitAnalyticsTotals.md)
- [ProfileAudiencesChanges](docs/ProfileAudiencesChanges.md)
- [ProjectedTier](docs/ProjectedTier.md)
- [PromoteExperiment](docs/PromoteExperiment.md)
- [RedeemLoyaltyPointsBlock](docs/RedeemLoyaltyPointsBlock.md)
- [RedeemLoyaltyPointsBlock1Value](docs/RedeemLoyaltyPointsBlock1Value.md)
- [RedeemReferralEffectProps](docs/RedeemReferralEffectProps.md)
- [RedeemableCoupon](docs/RedeemableCoupon.md)
- [ReduceSelectorStep](docs/ReduceSelectorStep.md)
- [Referral](docs/Referral.md)
- [ReferralConstraints](docs/ReferralConstraints.md)
- [ReferralCreatedEffectProps](docs/ReferralCreatedEffectProps.md)
- [ReferralRejectionReason](docs/ReferralRejectionReason.md)
- [RejectCouponEffectProps](docs/RejectCouponEffectProps.md)
- [RejectReferralEffectProps](docs/RejectReferralEffectProps.md)
- [RemoveFromAudienceEffectProps](docs/RemoveFromAudienceEffectProps.md)
- [RemoveItemCatalogAction](docs/RemoveItemCatalogAction.md)
- [RemoveManyItemsCatalogAction](docs/RemoveManyItemsCatalogAction.md)
- [ReopenSessionResponse](docs/ReopenSessionResponse.md)
- [RequestStatus](docs/RequestStatus.md)
- [RequestType](docs/RequestType.md)
- [ReserveCouponBlock](docs/ReserveCouponBlock.md)
- [ReserveCouponEffectProps](docs/ReserveCouponEffectProps.md)
- [ResponseContentObject](docs/ResponseContentObject.md)
- [Return](docs/Return.md)
- [ReturnIntegrationRequest](docs/ReturnIntegrationRequest.md)
- [ReturnedCartItem](docs/ReturnedCartItem.md)
- [ReverseSelectorStep](docs/ReverseSelectorStep.md)
- [ReviewRisksRequest](docs/ReviewRisksRequest.md)
- [Revision](docs/Revision.md)
- [RevisionActivation](docs/RevisionActivation.md)
- [RevisionActivationRequest](docs/RevisionActivationRequest.md)
- [RevisionVersion](docs/RevisionVersion.md)
- [Reward](docs/Reward.md)
- [RewardBudget](docs/RewardBudget.md)
- [RewardBudgetLimitCounter](docs/RewardBudgetLimitCounter.md)
- [RewardBudgetWithLimitCounter](docs/RewardBudgetWithLimitCounter.md)
- [RewardCatalogItem](docs/RewardCatalogItem.md)
- [RewardEligibility](docs/RewardEligibility.md)
- [RewardEligibilityFailureDetails](docs/RewardEligibilityFailureDetails.md)
- [RewardPointsRequired](docs/RewardPointsRequired.md)
- [RewardUnlockRejection](docs/RewardUnlockRejection.md)
- [RewardWithBudgets](docs/RewardWithBudgets.md)
- [RewardWithUnlocks](docs/RewardWithUnlocks.md)
- [Risk](docs/Risk.md)
- [RiskAffectedEntityItem](docs/RiskAffectedEntityItem.md)
- [RiskCriticalityUpdate](docs/RiskCriticalityUpdate.md)
- [RiskDetail](docs/RiskDetail.md)
- [RiskNotification](docs/RiskNotification.md)
- [RisksConfig](docs/RisksConfig.md)
- [Role](docs/Role.md)
- [RoleAssign](docs/RoleAssign.md)
- [RoleMembership](docs/RoleMembership.md)
- [RoleV2](docs/RoleV2.md)
- [RoleV2ApplicationDetails](docs/RoleV2ApplicationDetails.md)
- [RoleV2Base](docs/RoleV2Base.md)
- [RoleV2PermissionSet](docs/RoleV2PermissionSet.md)
- [RoleV2Permissions](docs/RoleV2Permissions.md)
- [RoleV2Readonly](docs/RoleV2Readonly.md)
- [RoleV2RolesGroup](docs/RoleV2RolesGroup.md)
- [RolesV2Thresholds](docs/RolesV2Thresholds.md)
- [RollbackAddedLoyaltyPointsEffectProps](docs/RollbackAddedLoyaltyPointsEffectProps.md)
- [RollbackCouponEffectProps](docs/RollbackCouponEffectProps.md)
- [RollbackDeductedLoyaltyPointsEffectProps](docs/RollbackDeductedLoyaltyPointsEffectProps.md)
- [RollbackDiscountEffectProps](docs/RollbackDiscountEffectProps.md)
- [RollbackIncreasedAchievementProgressEffectProps](docs/RollbackIncreasedAchievementProgressEffectProps.md)
- [RollbackIncreasedAchievementProgressPerItemEffectProps](docs/RollbackIncreasedAchievementProgressPerItemEffectProps.md)
- [RollbackReferralEffectProps](docs/RollbackReferralEffectProps.md)
- [RollbackTierBoostEffectProps](docs/RollbackTierBoostEffectProps.md)
- [RollbackUseRewardEffectProps](docs/RollbackUseRewardEffectProps.md)
- [Rule](docs/Rule.md)
- [RuleEligibility](docs/RuleEligibility.md)
- [RuleEligibilityFailureDetails](docs/RuleEligibilityFailureDetails.md)
- [RuleFailureReason](docs/RuleFailureReason.md)
- [RuleMetadata](docs/RuleMetadata.md)
- [RuleMetadataEligibility](docs/RuleMetadataEligibility.md)
- [RuleV2](docs/RuleV2.md)
- [Ruleset](docs/Ruleset.md)
- [RulesetV2](docs/RulesetV2.md)
- [SSOConfig](docs/SSOConfig.md)
- [SamlConnection](docs/SamlConnection.md)
- [SamlConnectionInternal](docs/SamlConnectionInternal.md)
- [SamlConnectionMetadata](docs/SamlConnectionMetadata.md)
- [SamlLoginEndpoint](docs/SamlLoginEndpoint.md)
- [ScalarCheckAttributeBlock](docs/ScalarCheckAttributeBlock.md)
- [ScimBaseGroup](docs/ScimBaseGroup.md)
- [ScimBaseUser](docs/ScimBaseUser.md)
- [ScimBaseUserName](docs/ScimBaseUserName.md)
- [ScimGroup](docs/ScimGroup.md)
- [ScimGroupMember](docs/ScimGroupMember.md)
- [ScimGroupsListResponse](docs/ScimGroupsListResponse.md)
- [ScimNewUser](docs/ScimNewUser.md)
- [ScimPatchOperation](docs/ScimPatchOperation.md)
- [ScimPatchRequest](docs/ScimPatchRequest.md)
- [ScimResource](docs/ScimResource.md)
- [ScimResourceTypesListResponse](docs/ScimResourceTypesListResponse.md)
- [ScimSchemaResource](docs/ScimSchemaResource.md)
- [ScimSchemasListResponse](docs/ScimSchemasListResponse.md)
- [ScimServiceProviderConfigResponse](docs/ScimServiceProviderConfigResponse.md)
- [ScimServiceProviderConfigResponseBulk](docs/ScimServiceProviderConfigResponseBulk.md)
- [ScimServiceProviderConfigResponseChangePassword](docs/ScimServiceProviderConfigResponseChangePassword.md)
- [ScimServiceProviderConfigResponseFilter](docs/ScimServiceProviderConfigResponseFilter.md)
- [ScimServiceProviderConfigResponsePatch](docs/ScimServiceProviderConfigResponsePatch.md)
- [ScimServiceProviderConfigResponseSort](docs/ScimServiceProviderConfigResponseSort.md)
- [ScimUser](docs/ScimUser.md)
- [ScimUsersListResponse](docs/ScimUsersListResponse.md)
- [SecondaryDeployment](docs/SecondaryDeployment.md)
- [SelectSelectorStep](docs/SelectSelectorStep.md)
- [SelectSelectorStepFrom](docs/SelectSelectorStepFrom.md)
- [Selector](docs/Selector.md)
- [SelectorStep](docs/SelectorStep.md)
- [SelectorValueMapRef](docs/SelectorValueMapRef.md)
- [Session](docs/Session.md)
- [SetDiscountEffectProps](docs/SetDiscountEffectProps.md)
- [SetDiscountPerAdditionalCostEffectProps](docs/SetDiscountPerAdditionalCostEffectProps.md)
- [SetDiscountPerAdditionalCostPerItemEffectProps](docs/SetDiscountPerAdditionalCostPerItemEffectProps.md)
- [SetDiscountPerItemEffectProps](docs/SetDiscountPerItemEffectProps.md)
- [SetLoyaltyPointsExpiryDateEffectProps](docs/SetLoyaltyPointsExpiryDateEffectProps.md)
- [ShowBundleMetadataEffectProps](docs/ShowBundleMetadataEffectProps.md)
- [ShowNotificationBlock](docs/ShowNotificationBlock.md)
- [ShowNotificationEffectProps](docs/ShowNotificationEffectProps.md)
- [SkuUnitAnalytics](docs/SkuUnitAnalytics.md)
- [SkuUnitAnalyticsDataPoint](docs/SkuUnitAnalyticsDataPoint.md)
- [SlotDef](docs/SlotDef.md)
- [SortSelectorStep](docs/SortSelectorStep.md)
- [SortSelectorStepField](docs/SortSelectorStepField.md)
- [StartAchievementProgressEffectProps](docs/StartAchievementProgressEffectProps.md)
- [Store](docs/Store.md)
- [StrikethroughChangedItem](docs/StrikethroughChangedItem.md)
- [StrikethroughCustomEffectPerItemProps](docs/StrikethroughCustomEffectPerItemProps.md)
- [StrikethroughDebugResponse](docs/StrikethroughDebugResponse.md)
- [StrikethroughEffect](docs/StrikethroughEffect.md)
- [StrikethroughPriceNotification](docs/StrikethroughPriceNotification.md)
- [StrikethroughPriceNotificationPolicy](docs/StrikethroughPriceNotificationPolicy.md)
- [StrikethroughSetDiscountPerItemEffectProps](docs/StrikethroughSetDiscountPerItemEffectProps.md)
- [StrikethroughSetDiscountPerItemMemberEffectProps](docs/StrikethroughSetDiscountPerItemMemberEffectProps.md)
- [StrikethroughTrigger](docs/StrikethroughTrigger.md)
- [SummarizeCampaignStoreBudget200Response](docs/SummarizeCampaignStoreBudget200Response.md)
- [SummaryCampaignStoreBudget](docs/SummaryCampaignStoreBudget.md)
- [SupportBalances](docs/SupportBalances.md)
- [SupportCustomerProfile](docs/SupportCustomerProfile.md)
- [SupportRequest](docs/SupportRequest.md)
- [SupportRequestInput](docs/SupportRequestInput.md)
- [TalangAttribute](docs/TalangAttribute.md)
- [TalangAttributeVisibility](docs/TalangAttributeVisibility.md)
- [TemplateArgDef](docs/TemplateArgDef.md)
- [TemplateDef](docs/TemplateDef.md)
- [TemplateLimitConfig](docs/TemplateLimitConfig.md)
- [TemplateParameter](docs/TemplateParameter.md)
- [Tier](docs/Tier.md)
- [TierBlockReference](docs/TierBlockReference.md)
- [TierDowngradeData](docs/TierDowngradeData.md)
- [TierDowngradeNotification](docs/TierDowngradeNotification.md)
- [TierDowngradeNotificationPolicy](docs/TierDowngradeNotificationPolicy.md)
- [TierUpgradeData](docs/TierUpgradeData.md)
- [TierUpgradeNotification](docs/TierUpgradeNotification.md)
- [TierUpgradeNotificationPolicy](docs/TierUpgradeNotificationPolicy.md)
- [TierWillDowngradeData](docs/TierWillDowngradeData.md)
- [TierWillDowngradeNotification](docs/TierWillDowngradeNotification.md)
- [TierWillDowngradeNotificationPolicy](docs/TierWillDowngradeNotificationPolicy.md)
- [TierWillDowngradeNotificationTrigger](docs/TierWillDowngradeNotificationTrigger.md)
- [TimePoint](docs/TimePoint.md)
- [TransferLoyaltyCard](docs/TransferLoyaltyCard.md)
- [TriggerCustomEffectBlock](docs/TriggerCustomEffectBlock.md)
- [TriggerCustomEffectBlock1Target](docs/TriggerCustomEffectBlock1Target.md)
- [TriggerWebhookBlock](docs/TriggerWebhookBlock.md)
- [TriggerWebhookEffectProps](docs/TriggerWebhookEffectProps.md)
- [TwoFAConfig](docs/TwoFAConfig.md)
- [UnaryCheckAttributeBlock](docs/UnaryCheckAttributeBlock.md)
- [UnlockRewardEffectProps](docs/UnlockRewardEffectProps.md)
- [UpdateAccount](docs/UpdateAccount.md)
- [UpdateAchievement](docs/UpdateAchievement.md)
- [UpdateAchievementProgressBlock](docs/UpdateAchievementProgressBlock.md)
- [UpdateAchievementProgressBlock1Value](docs/UpdateAchievementProgressBlock1Value.md)
- [UpdateAchievementV2](docs/UpdateAchievementV2.md)
- [UpdateApplication](docs/UpdateApplication.md)
- [UpdateApplicationAPIKey](docs/UpdateApplicationAPIKey.md)
- [UpdateApplicationCIF](docs/UpdateApplicationCIF.md)
- [UpdateAttributeEffectProps](docs/UpdateAttributeEffectProps.md)
- [UpdateAttributeValueBlock](docs/UpdateAttributeValueBlock.md)
- [UpdateAttributeValueBlock1Target](docs/UpdateAttributeValueBlock1Target.md)
- [UpdateAudience](docs/UpdateAudience.md)
- [UpdateAudienceMembershipBlock](docs/UpdateAudienceMembershipBlock.md)
- [UpdateBlueprint](docs/UpdateBlueprint.md)
- [UpdateCampaign](docs/UpdateCampaign.md)
- [UpdateCampaignCollection](docs/UpdateCampaignCollection.md)
- [UpdateCampaignEvaluationGroup](docs/UpdateCampaignEvaluationGroup.md)
- [UpdateCampaignGroup](docs/UpdateCampaignGroup.md)
- [UpdateCampaignTemplate](docs/UpdateCampaignTemplate.md)
- [UpdateCatalog](docs/UpdateCatalog.md)
- [UpdateCollection](docs/UpdateCollection.md)
- [UpdateCoupon](docs/UpdateCoupon.md)
- [UpdateCouponBatch](docs/UpdateCouponBatch.md)
- [UpdateCustomEffect](docs/UpdateCustomEffect.md)
- [UpdateCustomerProfileV2409Response](docs/UpdateCustomerProfileV2409Response.md)
- [UpdateCustomerSessionV2409Response](docs/UpdateCustomerSessionV2409Response.md)
- [UpdateDigitalPassTemplate](docs/UpdateDigitalPassTemplate.md)
- [UpdateExperiment](docs/UpdateExperiment.md)
- [UpdateExperimentBlueprint](docs/UpdateExperimentBlueprint.md)
- [UpdateExperimentVariant](docs/UpdateExperimentVariant.md)
- [UpdateExperimentVariantArray](docs/UpdateExperimentVariantArray.md)
- [UpdateExperimentVariantName](docs/UpdateExperimentVariantName.md)
- [UpdateExportJob](docs/UpdateExportJob.md)
- [UpdateIntegrationHubMarketplaceConfiguration](docs/UpdateIntegrationHubMarketplaceConfiguration.md)
- [UpdateLoyaltyCard](docs/UpdateLoyaltyCard.md)
- [UpdateLoyaltyCardRequest](docs/UpdateLoyaltyCardRequest.md)
- [UpdateLoyaltyPointsExpiryBlock](docs/UpdateLoyaltyPointsExpiryBlock.md)
- [UpdateLoyaltyProgram](docs/UpdateLoyaltyProgram.md)
- [UpdateLoyaltyProgramMembershipBlock](docs/UpdateLoyaltyProgramMembershipBlock.md)
- [UpdateLoyaltyProgramTier](docs/UpdateLoyaltyProgramTier.md)
- [UpdatePicklist](docs/UpdatePicklist.md)
- [UpdatePriceType](docs/UpdatePriceType.md)
- [UpdateReferral](docs/UpdateReferral.md)
- [UpdateReferralBatch](docs/UpdateReferralBatch.md)
- [UpdateReward](docs/UpdateReward.md)
- [UpdateRewardBudget](docs/UpdateRewardBudget.md)
- [UpdateRiskNotification](docs/UpdateRiskNotification.md)
- [UpdateRole](docs/UpdateRole.md)
- [UpdateStore](docs/UpdateStore.md)
- [UpdateSupportRequest](docs/UpdateSupportRequest.md)
- [UpdateTierBlock](docs/UpdateTierBlock.md)
- [UpdateTierBlock1Program](docs/UpdateTierBlock1Program.md)
- [UpdateUser](docs/UpdateUser.md)
- [UseRewardEffectProps](docs/UseRewardEffectProps.md)
- [User](docs/User.md)
- [UserEntity](docs/UserEntity.md)
- [ValueMap](docs/ValueMap.md)
- [Webhook](docs/Webhook.md)
- [WebhookAuthentication](docs/WebhookAuthentication.md)
- [WebhookAuthenticationBase](docs/WebhookAuthenticationBase.md)
- [WebhookAuthenticationBaseBasic](docs/WebhookAuthenticationBaseBasic.md)
- [WebhookAuthenticationBaseCustom](docs/WebhookAuthenticationBaseCustom.md)
- [WebhookAuthenticationBasic](docs/WebhookAuthenticationBasic.md)
- [WebhookAuthenticationCustom](docs/WebhookAuthenticationCustom.md)
- [WebhookAuthenticationDataBasic](docs/WebhookAuthenticationDataBasic.md)
- [WebhookAuthenticationDataCustom](docs/WebhookAuthenticationDataCustom.md)
- [WebhookAuthenticationEntity](docs/WebhookAuthenticationEntity.md)
- [WebhookAuthenticationWebhookRef](docs/WebhookAuthenticationWebhookRef.md)
- [WebhookBlockReference](docs/WebhookBlockReference.md)
- [WebhookWithOutgoingIntegrationDetails](docs/WebhookWithOutgoingIntegrationDetails.md)
- [WillAwardGiveawayEffectProps](docs/WillAwardGiveawayEffectProps.md)
- [WithinCheckAttributeBlock](docs/WithinCheckAttributeBlock.md)
- [WithinCheckAttributeBlock1End](docs/WithinCheckAttributeBlock1End.md)
- [WithinCheckAttributeBlock1Start](docs/WithinCheckAttributeBlock1Start.md)

### Authorization

Authentication schemes defined for the API:

#### api_key_v1

- **Type**: API key
- **API key parameter name**: `Authorization`
- **Location**: HTTP header
