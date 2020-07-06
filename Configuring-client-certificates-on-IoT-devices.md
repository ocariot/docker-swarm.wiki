## Procedure for generating, signing, deploying and renewing the certificates used in the devices

**STEP 01** - Download the `generateDeviceCerts.sh` script. This responsible for generating the private and the CSR to be used for signing. To do this, access the following link:

[generateDeviceCerts.sh](https://github.com/ocariot/docker-swarm/blob/master/util/generateDeviceCerts.sh)
 
**STEP 02** - Run the `generateDeviceCerts.sh` script. It is possible to generate the private key and .csr by calling the script without passing any parameters. In this case, the files `private.key` (private key) and `request.csr` (public key that will be signed) will be generated in the script execution directory, in addition, the csr will be displayed on the console in a format commonly used by clients with UI. The following is an example of using the script in the situation described:

``` 
$ ./generateDeviceCerts.sh
```

If you only want to generate the csr, you must pass the -k parameter and the path where the file containing the private key is located.

``` 
$ ./generateDeviceCerts.sh -k private.key
```

**STEP 03** - Request the signature of the certificate by the private certifying entity, this through the following route:

```
POST - /v1/institutions/{institution_id}/devices/{device_id}/pki
```

To make the request, you must be authenticated on the OCARIoT platform with the administrator user and already have a registered institution and device. Finally, the body of the request must send the CSR previously generated and the validity period of the certificate to be signed, all through the following JSON object:

``` json
{
  "csr": "-----BEGIN CERTIFICATE REQUEST...",
  "ttl": 8760
}
```

The response to the request will be a JSON object that will contain the signed certificate, the public certificate of the CA and the expiration time of the certificate. Thus, follow the example:

``` json
{
  "certificate": "-----BEGIN CERTIFICATE...",
  "ca": "-----BEGIN CERTIFICATE...",
  "exp": 1623781154
}
```

**STEP 04** - Implement the certificate on the device and publish the data collected on the following route:

```
POST - /v1/institutions/{institution_id}/environments
POST - /v1/children/{username}/weights
```
> For more information on this route, consult the API documentation.

:pushpin: NOTE: The specific hostname for devices must be used in conjunction with the client certificates obtained previously, so it will not be necessary to authenticate the device by JWT token.

**STEP 05** - It is also possible to use the certificate renewal route without the need to authenticate the device with the JWT token. For this, a request must be made for the following route:

```
POST - /v1/institutions/{institution_id}/devices/{device_id}/pki/renew
```
In this request, no body will be passed, just make sure that the request is being made using the specific hostname for devices in conjunction with the client certificates obtained previously. You must also ensure that the client certificate used for this request has not expired.

The response to the request will be a JSON object that will contain the signed certificate, the public CA certificate and the expiration time of the certificate. Thus, follow the example:

```json
{
  "certificate": "-----BEGIN CERTIFICATE...",
  "ca": "-----BEGIN CERTIFICATE...",
  "exp": 1623781154
}
```

:pushpin: NOTE: The client certificate used in this request will be automatically invalidated and new requests can only be made with the certificate returned in the reply to the renewal request.
