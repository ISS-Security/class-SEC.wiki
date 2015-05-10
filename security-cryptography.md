# Cryptography

## Encryption
### Readings and Examples
- [EBC vs. CBC](http://en.wikipedia.org/wiki/Block_cipher_modes_of_operation#Cipher-block_chaining_.28CBC.29)
- [Ruby AES Encryption using OpenSSL](https://gist.github.com/byu/99651)

### Encryption packages
- [RbNaCl](https://github.com/cryptosphere/rbnacl)
  - [Installing RbNaCl + libsodium as a single gem](https://github.com/cryptosphere/rbnacl-libsodium)
  - [SecretBox: Symmetric Key Encryption](https://github.com/cryptosphere/rbnacl/wiki/Secret-Key-Encryption)
  - [Box: Asymmetric Public-Key Encryption](https://github.com/cryptosphere/rbnacl/wiki/Public-Key-Encryption)
  - [SimpleBox: Easy Asymmetric Public-Key Encryption (automatic nonces)](https://github.com/cryptosphere/rbnacl/wiki/SimpleBox)

## Hashing
- Non-password Hashing
  - [Cryptography O:r How I Learned to Stop Worrying, and Love AES](http://rubylearning.com/blog/2011/07/18/cryptography-or-how-i-learned-to-stop-worrying-and-love-aes/)
- Password Hashing
  - password storage strategies
    - [3 Wrong Ways to Store a Password][http://adambard.com/blog/3-wrong-ways-to-store-a-password/]
    - [How to store salt?](http://security.stackexchange.com/questions/17421/how-to-store-salt)
  - password hashing algorithms
    - [Enough With the Salts: Updates on Secure Password Schemes](http://chargen.matasano.com/chargen/2015/3/26/enough-with-the-salts-updates-on-secure-password-schemes.html)
      - key-stretching hash algorithms
      - scrypt vs. bcrypt vs. PBKDF2
    - [Scrypt for Ruby](https://github.com/pbhogan/scrypt)
    - [RbNaCl: Password Hashing (Scrypt)](https://github.com/cryptosphere/rbnacl/wiki/Password-Hashing)

## Certificates
- [Stop Paying For SSL Certificates You Don't Need](https://www.tinfoilsecurity.com/blog/stop-paying-for-ssl-certificates-you-dont-need-openssl-ca-tutorial-guide-how-to)
- [Create a self-signed certificate using ruby-openssl](https://gist.github.com/nickyp/886884)

## Key Escrow and Splitting
- [In depth security: splitting key in different places](http://security.stackexchange.com/questions/24024/in-depth-security-splitting-key-in-different-places)
- [Key splitting](http://crypto.stackexchange.com/questions/1048/how-to-require-two-keyholders-to-decrypt-a-document)
