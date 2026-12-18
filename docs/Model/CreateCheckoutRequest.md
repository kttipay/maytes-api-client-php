# CreateCheckoutRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**merchant_order_id** | **string** |  | [optional]
**merchant_expires_at** | **\DateTime** |  | [optional]
**total_amount** | **int** |  |
**currency** | **string** |  |
**return_url** | **string** |  |
**cancel_url** | **string** |  |
**items** | [**\MaytesApiClient\Model\LineItem[]**](LineItem.md) |  |
**fees** | [**\MaytesApiClient\Model\CheckoutFee[]**](CheckoutFee.md) |  | [optional]
**discounts** | [**\MaytesApiClient\Model\CheckoutDiscount[]**](CheckoutDiscount.md) |  | [optional]
**tax** | [**\MaytesApiClient\Model\Tax**](Tax.md) |  | [optional]
**shipping_amount** | **int** |  | [optional]
**customer_data** | [**\MaytesApiClient\Model\CustomerData**](CustomerData.md) |  | [optional]
**metadata** | **array<string,mixed>** |  | [optional]
**allocation_model** | **string** |  | [optional]
**site_reference** | **string** | Your own reference of the site this checkout is for, when you sell for several sites, exactly as set up with Maytes (case-sensitive). Get checkout returns that site. Sites must be turned on for your account. | [optional]
**friends** | [**\MaytesApiClient\Model\CheckoutFriends**](CheckoutFriends.md) | Who the customer is expected to split with. Pre-fills their share and allocation screens; the customer can still change it. Personal data — send it only when you hold it. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
