# Authentication

## Authentication Strategies

### HTTP Authentication Strategies
- [Sinatara and HTTP Auth (Basic/Digest)](http://recipes.sinatrarb.com/p/middleware/rack_auth_basic_and_digest)
- [HTTP Basic Authentication](http://en.wikipedia.org/wiki/Basic_access_authentication)
  - [Sinatra HTTP Basic Authentication](http://stackoverflow.com/questions/21540582/sinatra-http-basic-authentication-get-user-and-keep-to-use-inside-routes)
  - [Why HTTP Basic Auth is Bad](http://adrianotto.com/2013/02/why-http-basic-auth-is-bad/)
  - [Why the Hell Does your API Still Use Basic Auth?](http://swaggadocio.com/post/48223179207/why-the-hell-does-your-api-still-use-http-basic)
- HTTP Digest Authentication
  - [Digest access authentication](http://en.wikipedia.org/wiki/Digest_access_authentication)

### Password based authentication
- Password Hashing
  - password hashing algorithms
    - [Enough With the Salts: Updates on Secure Password Schemes](http://chargen.matasano.com/chargen/2015/3/26/enough-with-the-salts-updates-on-secure-password-schemes.html)
      - key-stretching hash algorithms
      - scrypt vs. bcrypt vs. PBKDF2
  - [Scrypt](http://en.wikipedia.org/wiki/Scrypt)
    - [Scrypt for Ruby](https://github.com/pbhogan/scrypt)
    - [RbNaCl: Password Hashing (Scrypt)](https://github.com/cryptosphere/rbnacl/wiki/Password-Hashing)
  - Password storage strategies
    - [3 Wrong Ways to Store a Password][http://adambard.com/blog/3-wrong-ways-to-store-a-password/]
    - [How to store salt?](http://security.stackexchange.com/questions/17421/how-to-store-salt)
- Password Strategies
  - [XKCD: Password Strength](https://xkcd.com/936/)

## Authentication Gems
### Warden
- [Sinatra Warden Example](https://github.com/sklise/sinatra-warden-example)
- [Sinatra Authentication with Warden](https://coderwall.com/p/ellbgw/sinatra-authentication-with-warden)
  - [Sinatra Site Template (SST) => Sinatra Warden Template](https://github.com/erikwco/sinatra-warden-template)
- [Wiring up Warden & Sinatra](http://mikeebert.tumblr.com/post/27097231613/wiring-up-warden-sinatra)

### Shield
- [Shield repo](https://github.com/cyx/shield)
- [Simple Two-Factor Auth with Shield](http://www.techfreak.net/2013/06/05/simple-two-factor-auth-with-shield.html)

## Two-Factor Authentication
### Gems for 2FA
- [Simple Two-Factor Auth with Shield](http://www.techfreak.net/2013/06/05/simple-two-factor-auth-with-shield.html)

### 2FA Services
- [Authy](https://github.com/authy/authy-ruby)
  - [How Authy Built A Fault-Tolerant Two-Factor Authentication Service](http://stackshare.io/posts/how-authy-built-a-fault-tolerant-two-factor-authentication-service/)
