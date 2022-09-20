# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [rpc/requests/requests.proto](#rpc_requests_requests-proto)
    - [CancelCWRequest](#velmie-wallet-accounts-CancelCWRequest)
    - [CreateCARequest](#velmie-wallet-accounts-CreateCARequest)
    - [CreateDARequest](#velmie-wallet-accounts-CreateDARequest)
    - [DRARequest](#velmie-wallet-accounts-DRARequest)
    - [ExecuteCWRequest](#velmie-wallet-accounts-ExecuteCWRequest)
    - [GetTransactionsByPurposesRequest](#velmie-wallet-accounts-GetTransactionsByPurposesRequest)
    - [GetTransactionsRequest](#velmie-wallet-accounts-GetTransactionsRequest)
    - [RequestResponse](#velmie-wallet-accounts-RequestResponse)
    - [Transaction](#velmie-wallet-accounts-Transaction)
    - [TransactionsResponse](#velmie-wallet-accounts-TransactionsResponse)
  
    - [Requests](#velmie-wallet-accounts-Requests)
  
- [Scalar Value Types](#scalar-value-types)



<a name="rpc_requests_requests-proto"></a>
<p align="right"><a href="#top">Top</a></p>

## rpc/requests/requests.proto



<a name="velmie-wallet-accounts-CancelCWRequest"></a>

### CancelCWRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| Id | [uint64](#uint64) |  |  |
| Reason | [string](#string) |  |  |






<a name="velmie-wallet-accounts-CreateCARequest"></a>

### CreateCARequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| InitiateUserId | [string](#string) |  |  |
| AccountId | [uint64](#uint64) |  |  |
| Amount | [string](#string) |  |  |
| Description | [string](#string) |  |  |
| DebitFromRevenueAccount | [bool](#bool) |  |  |
| ApplyIwtFee | [bool](#bool) |  |  |
| Details | [string](#string) |  |  |






<a name="velmie-wallet-accounts-CreateDARequest"></a>

### CreateDARequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| InitiateUserId | [string](#string) |  |  |
| AccountId | [uint64](#uint64) |  |  |
| Amount | [string](#string) |  |  |
| Description | [string](#string) |  |  |
| CreditToRevenueAccount | [bool](#bool) |  |  |






<a name="velmie-wallet-accounts-DRARequest"></a>

### DRARequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| CurrencyCode | [string](#string) |  |  |
| Amount | [string](#string) |  |  |
| Description | [string](#string) |  |  |






<a name="velmie-wallet-accounts-ExecuteCWRequest"></a>

### ExecuteCWRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| Id | [uint64](#uint64) |  |  |






<a name="velmie-wallet-accounts-GetTransactionsByPurposesRequest"></a>

### GetTransactionsByPurposesRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| RequestId | [uint64](#uint64) |  |  |
| Purposes | [string](#string) | repeated |  |






<a name="velmie-wallet-accounts-GetTransactionsRequest"></a>

### GetTransactionsRequest



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| RequestId | [uint64](#uint64) |  |  |






<a name="velmie-wallet-accounts-RequestResponse"></a>

### RequestResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| Id | [uint64](#uint64) |  |  |
| UserId | [string](#string) |  |  |
| Status | [string](#string) |  |  |
| BaseCurrencyCode | [string](#string) |  |  |
| ReferenceCurrencyCode | [string](#string) |  |  |
| Rate | [string](#string) |  |  |
| RateDesignation | [string](#string) |  |  |
| Amount | [string](#string) |  |  |
| InputAmount | [string](#string) |  |  |
| CreatedAt | [string](#string) |  |  |
| IsVisible | [bool](#bool) |  |  |






<a name="velmie-wallet-accounts-Transaction"></a>

### Transaction



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| Id | [uint64](#uint64) |  |  |
| RequestId | [uint64](#uint64) |  |  |
| Description | [string](#string) |  |  |
| Status | [string](#string) |  |  |
| Amount | [string](#string) |  |  |
| ShowAmount | [string](#string) |  |  |
| AvailableBalanceSnapshot | [string](#string) |  |  |
| CurrentBalanceSnapshot | [string](#string) |  |  |
| Type | [string](#string) |  |  |
| AccountId | [uint64](#uint64) |  |  |
| CardId | [uint32](#uint32) |  |  |
| RevenueAccountId | [uint64](#uint64) |  |  |
| Purpose | [string](#string) |  |  |
| CreatedAt | [string](#string) |  |  |
| UpdatedAt | [string](#string) |  |  |
| IsVisible | [bool](#bool) |  |  |






<a name="velmie-wallet-accounts-TransactionsResponse"></a>

### TransactionsResponse



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| transactions | [Transaction](#velmie-wallet-accounts-Transaction) | repeated |  |





 

 

 


<a name="velmie-wallet-accounts-Requests"></a>

### Requests


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| CreateDA | [CreateDARequest](#velmie-wallet-accounts-CreateDARequest) | [RequestResponse](#velmie-wallet-accounts-RequestResponse) | Creating an account debit request |
| CreateCA | [CreateCARequest](#velmie-wallet-accounts-CreateCARequest) | [RequestResponse](#velmie-wallet-accounts-RequestResponse) | Creating an account credit request |
| ExecuteCW | [ExecuteCWRequest](#velmie-wallet-accounts-ExecuteCWRequest) | [RequestResponse](#velmie-wallet-accounts-RequestResponse) | Execute Cryptocurrency Withdraw request |
| CancelCW | [CancelCWRequest](#velmie-wallet-accounts-CancelCWRequest) | [RequestResponse](#velmie-wallet-accounts-RequestResponse) | Cancel Cryptocurrency Withdraw request |
| CreateDRA | [DRARequest](#velmie-wallet-accounts-DRARequest) | [RequestResponse](#velmie-wallet-accounts-RequestResponse) | Create Deduct from revenue request |
| GetTransactionsByRequestId | [GetTransactionsRequest](#velmie-wallet-accounts-GetTransactionsRequest) | [TransactionsResponse](#velmie-wallet-accounts-TransactionsResponse) | Get Transactions by Request ID |
| GetTransactionsByRequestIdAndPurposes | [GetTransactionsByPurposesRequest](#velmie-wallet-accounts-GetTransactionsByPurposesRequest) | [TransactionsResponse](#velmie-wallet-accounts-TransactionsResponse) | GetTransactionsByRequestIdAndPurposes returns a list of transactions by Request ID and Purposes |

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

