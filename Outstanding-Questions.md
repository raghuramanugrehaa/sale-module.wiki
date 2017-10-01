sale-module    outstanding questions

1. **Payment Methods**: There is no API in MYOB to expose available payment in a company, temporarily using hard coded payment methods from API.

2. **Sales heads and Account names mapping**: In SRS, end-user calls sales details as Sales heads, and MYOB terminology is Account Names. In our current implementation, end user needs to select Account name based on sales head in UI. This needs to be configured in admin panel. If this is done, end-user no need to select Account names from UI.

3. **List of Sales Heads for a Store**: Now we are sending salesheads from backend API which is static one. In future we need to get this based on Admin panel configuration.
