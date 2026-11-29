# TL;DR

1. install as per usual.
2. set your allowed ips
3. 
4. browse to `/orderstatuslogsubmitted-monitor` and see the results 
   (you get more results when logged-in as admin)

## Outstanding issues (Silverstripe 6 review)

- composer.json: `sunnysideup/ecommerce` (OrderStatusLogSubmitted, EcommerceCountry) is used but not declared in `require`; it must be installed by the host project - minor.
