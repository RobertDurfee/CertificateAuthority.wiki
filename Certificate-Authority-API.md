REST API for certificate authority operations.

## Service: `ca.durfee.io`

The Certificate Authority API is provided by this service. It is recommended to use the provided [command-line interface](./Certificate-Authority-CLI). If your application needs to call this service using your own libraries, you should use the following information when making the API requests.

### Service Endpoint

The service endpoint is the base URL that specifies the network address of the API service. This service has the following endpoint and all URIs below are relative to this service endpoint:

```
https://ca.durfee.io
```

## REST Resource: [`certificateSigningRequests`](./REST-Resource:-certificateSigningRequests)

| Methods |   |
|:--|---|
| [`get`](./Method:-certificateSigningRequests.get) | `GET /certificateSigningRequests/{resourceId}` <br><br> Returns the specified certificate signing request. |
| [`insert`](./Method:-certificateSigningRequests.insert) | `POST /certificateSigningRequests` <br><br> Creates a certificate signing request using the data included in the request. |
| [`verify`](./Method:-certificateSigningRequests.verify) | `POST /certificateSigningRequests/{resourceId}/verify` <br><br> Verifies the specified certificate signing request. |
