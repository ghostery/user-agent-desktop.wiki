## Prepare DigiCert Certificate

DigiCert provides public keys in `p7b` format. They have to be converted to `pem`:

```
openssl pkcs7 -in ghostery_inc.p7b  -out ghostery_inc.pem -print_certs
```

Windows `signtool.exe` expects `p12` file with certificate chain and private key. To create one use:

```
openssl pkcs12 -export  -inkey  ghostery_com.key -in ghostery_inc.pem -out ghostery_inc.p12
```