# CheckoutRefund

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | The &#x60;refund_id&#x60; of the refund webhooks |
**merchant_refund_ref** | **string** |  |
**reason** | **string** |  |
**status** | **string** | &#x60;processing&#x60; until Stripe confirms, then &#x60;completed&#x60;; &#x60;failed&#x60; when the money could not be returned |
**amount** | **int** | Total across the payments refunded, in minor units |
**currency** | **string** |  |
**initiated_by** | [**\MaytesApiClient\Model\CheckoutRefundInitiatedBy**](CheckoutRefundInitiatedBy.md) |  |
**created_at** | **\DateTime** |  |
**completed_at** | **\DateTime** |  |
**payments** | [**\MaytesApiClient\Model\CheckoutRefundPayment[]**](CheckoutRefundPayment.md) | One entry per payment this refund returns money from |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
