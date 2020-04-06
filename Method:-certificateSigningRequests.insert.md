Creates a certificate signing request using the data included in the request.

## HTTP Request

```
POST https://ca.durfee.io/certificateSigningRequests
```

## Path Parameters

No path parameters are allowed.

## Query Parameters

No query parameters are allowed.

## Request Body

The request body contains data with the following structure:

```
{
    "csr": string
}
```

| Fields |   |
|:--|---|
| `csr` | `string` <br><br> The OpenSSL CSR. |

## Response Body

If successful, the response body contains data with the following structure:

```
{
    "id": string,
    "createdTimestamp": string,
    "modifiedTimestamp": string,
    "accessedTimestamp": string,
    "ca": string,
    "csr": string,
    "status": string,
    "cert": string
}
```

| Fields |   |
|:--|---|
| `id` | `string` <br><br> The unique identifier for the certificate signing request. This identifier is defined by the server. |
| `createdTimestamp` | `string` <br><br> The time when the certificate signing request was first created. |
| `modifiedTimestamp` | `string` <br><br> The time when the certificate signing request was last modified. |
| `accessedTimestamp` | `string` <br><br> The time when the certificate signing request was last accessed. |
| `ca` | `string` <br><br> The full certificate authority chain. |
| `csr` | `string` <br><br> The original provided OpenSSL CSR. |
| `status` | `'pending'\|'verified'\|'failed'` <br><br> The status of the certificate signing request. |
| `statusMessage` | `string` <br><br> Detailed information about the status of the certificate signing request. |
| `cert` | `string` <br><br> The resulting signed certificate. |

## `curl` Example

```
curl \
    -X POST \
    "https://ca.durfee.io/certificateSigningRequests" \
    -H "Content-Type: application/json" \
    -d '{
        "csr": "exampleCSR"
    }'
```