Tips for adding security headers for Nginx. 
Only write add_header Access-Control-Allow-Origin if specifically allowing certain websites or using * in extreme cases. 
Add a colon after the policy name if there is more than one setting. 
For X-Content-Type-Options nosniff; make sure CSS stylesheet link is type="text/css" . 
Don't add website code to the folders listed in your webserver root (the paths / listed in the Nginx config file.) 
add_header X-Content-Type-Options nosniff;
add_header Content-Security-Policy: "default-src 'self'; frame-ancestors 'self'; form-action 'self';";