#Tsugi Config

We have provided a very easy way to use Tsugi. 

You just need to setup the keys in your `.env` file. Like so:

```
TSUGI_DB=tsugi
TSUGI_DB_HOST=127.0.0.1
TSUGI_DB_USER=root
TSUGI_DB_PASS=root
TSUGI_DB_PREFIX=""
TSUGI_ADMIN_PASS=1234
TSUGI_SERVICE_NAME="TSUGI"
TSUGI_SERVICE_DESC=""
TSUGI_OWNER_NAME="Charles Severance"
TSUGI_OWNER_MAIL=""
TSUGI_PROVIDE_KEYS=false
TSUGI_GOOGLE_CLIENT_ID=false
TSUGI_GOOGLE_CLIENT_SECRET=false
TSUGI_GOOGLE_MAP_API_KEY=false
TSUGI_BADGE_ENCRYPT_PASSWORD=false
TUSIG_BADGE_ASSERT_SALT=false
TSUGI_PRODUCT_INSTANCE_GUID="lti2.example.com"
TSUGI_DEVELOPER=true
TSUGI_COOKIE_SECRET="warning:please-change-cookie-secret-a289b543"
TSUGI_COOKIE_NAME="TSUGIAUTO"
TSUGI_COOKIE_PAD="390b246ea9"
TSUGI_MAIL_DOMAIN=false
TSUGI_MAIL_SECRET="warning:please-change-mailsecret-92ds29"
TSUGI_MAILEOL="\n"
TSUGI_NONCE_CHECK=100
TSUGI_NONCE_TIME=1800
TSUGI_SESSION_SALT="warning:please-change-sessionsalt-89b543"
TSUGI_TIMEZONE="Pacific/Honolulu"
TSUGI_OLD_ANALYTICS_KEY=false
TSUGI_OLD_ANALYTICS_NAME=false
TSUGI_UNIVERSAL_ANALYTICS=false
TSUGI_OFFLINE=false
````

Fill out these config details to best suit your project. If you do not know what the key means or what to change it to, leave it to its default value above. 