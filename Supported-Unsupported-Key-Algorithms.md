Please feel free to edit this page. :-)

# SSH key algorithms

## Supported ones
- RSA2048

## Unsupported ones
- ED25519

## Other tips
- > It should also be recommended that people store their keys in the more compatible PEM format, not the newer openssh format (i.e. to not use the -o flag when using ssh-keygen). [Issue205 @savyajha](https://github.com/mssun/passforios/issues/205)
- Some keys starting with `-----BEGIN OPENSSH PRIVATE KEY-----` may not be supported. [Issue218 @maximbaz](https://github.com/mssun/passforios/issues/218)

# PGP key algorithms

## Supported ones
- RSA4096

## Unsupported ones
- ED25519
