 
 
 apartment endpoints 
  admin:
		GET Users(List )
		GET User/{id}
		POS/PUT/DELETE User(with role: owner )
		
		
		
		
  Owner:
		POST/PUT/DELETE Tenant
		PUT Tenant
		DELETE Tenant
				
  
		POST/PUT/DELETE  family member
		POST/PUT/DELETE Assets
		
  Tenant:
		POST/PUT/DELETE  family member
		POST/PUT/DELETE Assets
		
  Security:
		POST/PUT/DELETE visitor/ Guest details
	
  Communication:
		POST Message
		GET Message
		DELETE Message