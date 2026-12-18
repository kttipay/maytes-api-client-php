# Checkout

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checkout_uuid** | **string** |  |
**merchant_order_id** | **string** |  |
**status** | **string** |  |
**transaction_ref** | **string** | Always null. Will be removed in a future API version. |
**checkout_url** | **string** |  |
**refund_url** | **string** | The Maytes refund screen for this checkout, for a popup in your own dashboard. Add &#x60;?refund&#x3D;full&#x60; or &#x60;?refund&#x3D;partial&#x60; to open on that step. Your staff sign in to the portal. |
**merchant_expires_at** | **\DateTime** |  |
**captured_at** | **\DateTime** |  |
**return_url** | **string** |  |
**cancel_url** | **string** |  |
**amount** | **int** |  |
**currency** | **string** |  |
**site** | [**\MaytesApiClient\Model\CheckoutSite**](CheckoutSite.md) | The site this checkout is for, or null when it names none. |
**service_fee** | [**\MaytesApiClient\Model\Fee**](Fee.md) |  |
**refunded_amount** | **int** |  |
**remaining_amount** | **int** |  |
**merchant_processor_fee** | **int** |  |
**merchant_service_fee** | **int** |  |
**last_refund_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
