# CheckoutPayment

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **string** | Use this to refund the payment |
**type** | **string** | What the payment is. Several payments can share a type; always target a payment by &#x60;uuid&#x60;. |
**status** | **string** |  |
**amount** | **int** | What the payer was charged, in minor units |
**service_fee_amount** | **int** | The part of &#x60;amount&#x60; that is the Maytes service fee; never refunded |
**captured_amount** | **int** | Null while the payment is only authorised |
**currency** | **string** |  |
**captured_at** | **\DateTime** |  |
**refunded_amount** | **int** | Completed refunds of this payment |
**refundable_amount** | **int** | The most a refund of this payment may take right now |
**receipt_number** | **string** | The Maytes receipt number (&#x60;MYT-…&#x60;) the payer can quote, shown in the portal. Null until captured. |
**provider_payment_intent_id** | **string** | The Stripe PaymentIntent id on your connected account |
**provider_charge_id** | **string** | The Stripe charge id on your connected account |
**payment_method** | [**\MaytesApiClient\Model\CheckoutPaymentMethod**](CheckoutPaymentMethod.md) |  |
**payer** | [**\MaytesApiClient\Model\CheckoutPaymentPayer**](CheckoutPaymentPayer.md) | Who paid a &#x60;payment_request&#x60;. Null on the buyer&#39;s own payments. |
**refunds** | [**\MaytesApiClient\Model\CheckoutPaymentRefund[]**](CheckoutPaymentRefund.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
