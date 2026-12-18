# RefundCheckoutPaymentRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**amount** | **int** | Amount to refund, in minor units. At most the payment&#39;s &#x60;refundable_amount&#x60;. |
**merchant_refund_ref** | **string** | Your own tag for this refund, sent back in the refund webhooks. It may repeat across refunds. | [optional]
**reason** | **string** | Free-text reason, sent back in the refund webhooks. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
