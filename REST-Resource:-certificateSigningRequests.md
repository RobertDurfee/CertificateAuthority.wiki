## Resource: `certificateSigningRequests`

Represents a certificate signing request.

A certificate signing request includes OpenSSL CSR. It also includes additional information about the status of the certificate signing request.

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

| Methods |   |
|:--|---|
| [`get`](./Method:-certificateSigningRequests.get) | Returns the specified certificate signing request. |
| [`insert`](./Method:-certificateSigningRequests.insert) | Creates a certificate signing request using the data included in the request. |
| [`verify`](./Method:-certificateSigningRequests.verify) | Verifies the specified certificate signing request. |