# User Login and Sessions

## User Registration and Login Lifecycle (applicable to Sinatra as well)
- [Rails: User/Password Authentication from Scratch, Part I](http://www.sitepoint.com/rails-userpassword-authentication-from-scratch-part-i/)
- [Rails: User/Password Authentication from Scratch, Part II](http://www.sitepoint.com/rails-userpassword-authentication-from-scratch-part-ii/)

## Authorization
- [Authorization using only Sinatra](http://stackoverflow.com/questions/3479737/sinatra-api-authentication)

## User Sessions
- [(Basic) How to enable sessions with sinatra](http://www.getlaura.com/how-to-enable-sessions-with-sinatra/)
  - `enable :sessions`
  - `use rack::session::cookie`
    - [`SECURITY WARNING: No secret option provided to Rack::Session::Cookie`](http://codefish.org/82/ruby/security-warning-no-secret-option-provided-to-racksessioncookie/)
  - `use rack::session::pool`
- [Securing Sinatra sessions](http://blog.fil.vasilak.is/securing-the-sinatra-micro-framework/)
  - Sinatra's Cookies
  - Sinatra's Sessions
    - MAC/HMAC: integrity vs. integrity+authentication
    - encrypted cookies
  - authenticity tokens
  - HTTPS
- [CSRF: Cross-site request forgery](http://en.wikipedia.org/wiki/Cross-site_request_forgery)
  - [rack_csrf gem](https://github.com/baldowl/rack_csrf)
  - [Anti-CSRF tokens in Rails](http://stackoverflow.com/questions/941594/understand-rails-authenticity-token/1571900#1571900)
