Verifies the specified certificate signing request.

_(The REST API endpoint handler code can be found [here](../blob/master/api/main.js#L204).)_

## HTTP Request

```
POST https://ca.durfee.io/certificateSigningRequests/{resourceId}/verify
```

## Path Parameters

| Parameters |   |
|:--|---|
| `resourceId` | `string` <br><br> The unique identifier of the certificate signing resource to verify. This identifier is defined by the server. |

## Query Parameters

No query parameters are allowed.

## Request Body

The request body contains data with the following structure:

```
{
    "verificationCode": string
}
```

| Fields |   |
|:--|---|
| `verificationCode` | `string` <br><br> The verification code emailed to the specified CSR's email address. |

## Response Body

If successful, the response body contains data with the following structure:

```
{
    "id": string,
    "createdTimestamp": string,
    "modifiedTimestamp": string,
    "accessedTimestamp": string,
    "csr": string,
    "status": string,
    "statusMessage": string,
    "cert": string
}
```

| Fields |   |
|:--|---|
| `id` | `string` <br><br> The unique identifier for the certificate signing request. This identifier is defined by the server. |
| `createdTimestamp` | `string` <br><br> The time when the certificate signing request was first created. |
| `modifiedTimestamp` | `string` <br><br> The time when the certificate signing request was last modified. |
| `accessedTimestamp` | `string` <br><br> The time when the certificate signing request was last accessed. |
| `csr` | `string` <br><br> The original provided OpenSSL CSR. |
| `status` | `'pending'\|'verified'\|'failed'` <br><br> The status of the certificate signing request. |
| `statusMessage` | `string` <br><br> Detailed information about the status of the certificate signing request. |
| `cert` | `string` <br><br> The resulting signed certificate. |

## `curl` Example

```
curl \
    --cacert ca.cert.pem \
    -X POST \
    "https://ca.durfee.io/certificateSigningRequests/5e7be4d894ab3d01651df603/verify" \
    -H "Content-Type: application/json" \
    -d '{
        "verificationCode": "exampleVerificationCode"
    }'
```