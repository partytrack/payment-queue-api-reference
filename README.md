# Payment Queue API Reference

## Submit a Payment

The payment queue provides an endpoint where payment details can be submitted. The X-Queue-ID header in the request specifies a unique ID which can be used for pulling down the submitted payment details. Once payment details are retrieved, the API flags the payments and will not return the same payments twice.

Details:

```
Host:                   https://ppq.partytrackservices.com
Method/Endpoint:        POST /payments
Required Headers:       Authorization: Basic <credentials>
                        Content-Type: application/json
                        X-Queue-ID: <unique queue ID>
Request Body:           JSON
Success Status Code:    201
Returns:                JSON
```

Request fields:

```
date *                    [String] Timestamp of the payment (yyyy-MM-ddTHH:mm:ss.zzzZ)
total *                   [String] Payment total
invoice *                 [String] Order # (max length 20)
cardType *                [String] Card type (max length 8, see below for valid types)
number *                  [String] Masked card/account number (max length 20)
expiry *                  [String] Card expiration (MMYYYY or leave blank for ACH) (max length 7)
billCompany *             [String] Billing company name (max length 50)
gatewayTransactionId *    [String] Unique identifier for this particular transaction (max length 70)
authCode *                [String] Authorization code (max length 12)
token *                   [String] External identifier for reference or token referencing the card/account (max length 36)
transactionType *         [String] "Card" or "Ach" (max length 15)
billAddress               [String] Billing address (max length 30)
billZipCode               [String] Billing zip code (max length 10)
isDebit                   [Boolean] Set to true if this is a card debit transaction
isPending                 [Boolean] Set to true if this is an ACH being initialized but not settled yet
convFee                   [String] Portion of the payment total that is a convenience fee

* Required
```

Support card type values (case-insensitive). Anything other than this defaults to a generic "Credit Card" payment type:

```
visa
amex
discover
mc
ach
```

Example request:

```
POST https://ppq.partytrackservices.com/payments
X-Queue-ID: e9ccc8be-813d-47e5-b721-312d1249c335

{
    "date": "2026-12-18T17:36:43.474Z",
    "total": "103.00",
    "invoice": "739-pt1",
    "cardType": "Visa",
    "number": "************1111",
    "expiry": "122030",
    "billCompany": "Demo Business",
    "gatewayTransactionId": "f1afd0e0-935a-48f1-97e8-eeec4b0c263e",
    "authCode": "OK1234",
    "token": "4111XXXXXXXX1111",
    "transactionType": "Card",
    "billAddress": "123 Main St.",
    "billZipCode": "04043",
    "isDebit": false,
    "isPending": false,
    "convFee": "3.00"
}
```

Example successful response:

```
Status: 201 (Created)
{
    "result": "e9ccc8be-813d-47e5-b721-312d1249c335"
}
```

Example failed response:

```
Status: 400 (BadRequest)
{
    "error": "\"date\" is required"
}
```
