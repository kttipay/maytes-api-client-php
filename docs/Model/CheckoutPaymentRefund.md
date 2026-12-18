# CheckoutPaymentRefund

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**refund_uuid** | **string** | The refund this belongs to, as listed by the refunds endpoint |
**amount** | **int** |  |
**method** | **string** | &#x60;hold_reduction&#x60;: taken out of an authorised additional before its capture, with no refund at Stripe |
**status** | **string** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned |
**failure_reason** | **string** |  |
**provider_refund_id** | **string** | The Stripe refund id (&#x60;re_…&#x60;) on your connected account |
**created_at** | **\DateTime** |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
