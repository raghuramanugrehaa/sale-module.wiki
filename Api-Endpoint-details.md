API endpoint details

............................

/sales

	GET	/:companyId/invoices				retrieve list of invoices
	GET 	/:companyId/invoices/:invoiceId			retrieve a single invoice
	POST	/:companyId/invoices				create invoice
	PUT	/:companyId/invoices/:invoiceId			update invoice
	DELETE	/:companyId/invoices/:invoiceId			Delete invoice

/media

	POST 	/:companyId/customerPayments			create customer payment record
	GET	/:companyId/customerPayments			retrieve all customer payments records
	GET	/:companyId/customerPayments/:id		retrieve a customer payment record
	DELETE	/:companyId/customerPayments/:id		delete a customer payment record


/sales/dependencies

	GET 	/:companyId					retrieve dependent myob details
	