Customer Status can be 
1. PENDING - Status is pending when customer is added to the system. For card payments, the status get changed to ACTIVE immediately. If the customer do not pay or issue with payment, the status will remain PENDING. 
2. ACTIVE - The status should remain active as long as the customer is active. 
3. EXPIRED - Status will change to EXPIRED immediately after the expiry date. Customer must pay within 7 days. 
4. SUSPEND - Member wants to keep the account in suspended status. Security deposit will be with the library. 
5. CANCEL - Membership cancelled. Security deposit will be refunded. 

custStatus.php to do - 
1. change the status from ACTIVE to EXPIRED on the date of expiry. Send reminder to pay. 
2. Identify customers for which the plan is expiring in next 7 days. Send reminder to pay. 
3. After 7 days, send email to change the status to SUSPEND and ask user to return the books. 

signup.php to do - 
1. when the customer enter the details, check for the email id and if it exists, take them directly to payment page after making necessary changes to custmaster/addressmaster/paymenttable. 
If customer status is PENDING, update the same cust id. Check what happened to the previous payment id. If it is still pending ( depending on what logic is put in response handler), update the same payment id or create new payment id. 

EXPIRED - Do not allow to sign-up. Go to renewal page. 
SUSPEND - Can renew with out security deposit.
CANCEL - Can renew but security deposit should be added. 
Entire plan concept has to be changed.
In payment Table - need a field for status if renewal plans are changed.
planmaster - include field for identifying plan type by including renewal or register or both. Some plans might be for both or somemight be just for register/renewal. program to check this plan based on membership status 

Change SELF & FEDEX in plan table and associated programs.

Looks like security deposit & one time charge has to be moved out of plan. 
Calculate all these amounts separately. 

All these require unique email id.

renewal.php 
Do not allow PENDING status to renew. redirect to payment page with old plan details or ask them to choose new plan

response handler - 
Check if the status is aborted/failure - what status to be updated. 
