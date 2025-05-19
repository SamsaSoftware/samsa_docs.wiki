Extract crt encrypted:
openssl pkcs12 -in STAR_DOMAIN_com.pfx -clcerts -nokeys -out STAR_DOMAIN_encrypted.crt


STAR_DOMAIN_encrypted.crt -> in dumocom is privateKey.crt


Extract key encrypted:
openssl pkcs12 -in STAR_DOMAIN_com.pfx -nocerts -out STAR_DOMAIN_encrypted.key


STAR_DOMAIN_encrypted.key -> iin dumocom is encryptedprivate.key (not used)


Change from simple key in pem key:
openssl rsa -in STAR_DOMAIN_encrypted.key -outform PEM -out STAR_DOMAIN_encrypted_pem.key


STAR_DOMAIN_encrypted_pem.key -> in dumocom is private.key


Extract pem:
openssl pkcs12 -in STAR_DOMAIN_com.pfx -cacerts -nokeys -out STAR_DOMAIN_cabundle.pem


STAR_DOMAIN_cabundle.pem -> in dumocom is private.ca.crt


Use this 3 files: STAR_DOMAIN_cabundle.pem STAR_DOMAIN_encrypted_pem.key STAR_DOMAIN_encrypted.crt


(privateKey.crt  private.key   private.ca.crt)
