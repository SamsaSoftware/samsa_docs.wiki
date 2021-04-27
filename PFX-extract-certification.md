Extract crt encrypted:
openssl pkcs12 -in STAR_DOMAIN_com.pfx -clcerts -nokeys -out STAR_DOMAIN_encrypted.crt

Extract key encrypted:
openssl pkcs12 -in STAR_DOMAIN_com.pfx -nocerts -out STAR_DOMAIN_encrypted.key

Change from simple key in pem key:
openssl rsa -in STAR_DOMAIN_encrypted.key -outform PEM -out STAR_DOMAIN_encrypted_pem.key

Extract pem:
openssl pkcs12 -in STAR_DOMAIN_com.pfx -cacerts -nokeys -out STAR_DOMAIN_cabundle.pem

Use this 3 files: STAR_DOMAIN_cabundle.pem STAR_DOMAIN_encrypted_pem.key STAR_DOMAIN_encrypted.crt