API endpoint details

............................

/sales

        GET					
          Get all invoice list          /sales/:companyId/invoices/:InvoiceID    /cf_uri}//Sale/Invoice/Service
	
        GET					
          Get a single invoice          /sales/:companyId/invoices               /cf_uri}//Sale/Invoice/Service/:invoiceId
		
	POST					
          create invoices               /sales/:companyId/invoices               /cf_uri}//Sale/Invoice/Service

	PUT			
          Update invoice                /sales/:companyId/invoices/:invoiceId    /{cf_uri}/Sale/Invoice/Service/:invoiceId

	DELETE			
          Delete a invoice              /sales/:companyId/invoices/:invoiceId    /{cf_uri}/Sale/Invoice/Service/:invoiceId             


/media

       GET				
       Get all customer payments records  /media/:companyId/customerPayments      /{cf_uri}/Sale/CustomerPayment

       GET	
       GET a customer payment record     /media/:companyId/customerPayments/:id  /{cf_uri}/Sale/CustomerPayment/:paymentID                                                                
                           
       POST 				
       create customer payment record    /media/:companyId/customerPayments      /{cf_uri}/Sale/CustomerPayment/:paymentID
                  
      DELETE			
      delete a customer payment record  /media/:companyId/customerPayments/:id   /{cf_uri}/Sale/CustomerPayment/:paymentID


/sales/dependencies

	GET 	/sales/dependencies/:companyId		 retrieve dependent myob details
                       
                /{cf_uri}/GeneralLedger/Account/$filter=Classification eq'Income' and IsActive eq true
                /{cf_uri}/Customer
                /{cf_uri}//GeneralLedger/TaxCode


	
