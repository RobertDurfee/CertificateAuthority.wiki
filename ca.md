## Name

`ca` - Command-line interface for certificate authority operations

_(The `ca` CLI code can be found [here](../blob/master/cli/main.js).)_

## Synopsis

[`ca`](#name)

## Description

The `ca` CLI manages interactions with the [Certificate Authority API](./Certificate-Authority-API). 

This is an interactive command that generates a new RSA private key, a certificate signing request, submits the certificate signing request to the [Certificate Authority API](./Certificate-Authority-API), and saves the resulting signed certificate.