API endpoint details

............................

/sales

        retrieve list of invoices GET   /:companyId/invoices                /{cf_uri}/Sale/Invoice/Service
        retrieve a single invoice GET 	/:companyId/invoices/:invoiceId     /{cf_uri}/Sale/Invoice/Service/:invoiceId
				
	POST	/:companyId/invoices				create invoice
                           ->Customer Contact API
                           ->Account API
                           ->Tax code API
	PUT	/:companyId/invoices/:invoiceId			update invoice
                           ->Customer Contact API
                           ->Account API
                           ->Tax code API
                           -> Invoices API
	DELETE	/:companyId/invoices/:invoiceId			Delete invoice
                           -> Invoices API


/media

	GET	/:companyId/customerPayments			retrieve all customer payments records
	GET	/:companyId/customerPayments/:id		retrieve a customer payment record                                                                
                            ->Customer Payment API
        POST 	/:companyId/customerPayments			create customer payment record
                            -> Account API
                            -> Customer API
                            -> Invoices API
	DELETE	/:companyId/customerPayments/:id		delete a customer payment record
                            ->Customer Payment API


/sales/dependencies

	GET 	/:companyId					retrieve dependent myob details
	
