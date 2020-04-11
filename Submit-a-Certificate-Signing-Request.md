Create a private key.

```
openssl genrsa -out <EMAIL_ADDRESS>.key.pem 4096
```

Create a certificate signing request.

```
openssl req -key <EMAIL_ADDRESS>.key.pem -new -sha256 -out <EMAIL_ADDRESS>.csr.pem
```

Submit the certificate signing request using the [`certificateSigningRequests.insert`](./Method:-certificateSigningRequests.insert) method.

```
curl \
    --cacert ca.cert.pem \
    -X POST \
    "https://ca.durfee.io/certificateSigningRequests" \
    -H "Content-Type: application/json" \
    -d "{ \"csr\": \"$(cat <EMAIL_ADDRESS>.csr.pem | sed ':a;N;$!ba;s/\n/\\n/g')\" }"
```

Record the returned certificate signing request ID. Check your email address for a verification code. Verify the certificate signing request using the [`certificateSigningRequests.verify`](./Method:-certificateSigningRequests.verify) method.

```
curl \
    --cacert ca.cert.pem \
    -X POST \
    "https://ca.durfee.io/certificateSigningRequests/<ID>/verify" \
    -d "{ \"verificationCode\": \"<VERIFICATION_CODE>\" }"
```

If you supplied the correct verification code, the signed certificate will be included in the response.

_(If you don't want to do this yourself, check out the interactive [command-line interface](./ca).)_