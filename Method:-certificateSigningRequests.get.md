Returns the specified certificate signing request.

## HTTP Request

```
GET https://ca.durfee.io/certificateSigningRequests/{resourceId}
```

## Path Parameters

| Parameters |   |
|:--|---|
| `resourceId` | `string` <br><br> The unique identified of the certificate signing request to return. This identified is defined by the server. |

## Query Parameters

No query parameters are allowed.

## Request Body

The request body must be empty.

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
| `cert` | `string` <br><br> The resulting, signed certificate. |

## `curl` Example

```
curl \
    -X GET \
    "https://ca.durfee.io/certificateSigningRequests/5e7be4d894ab3d01651df603"
```