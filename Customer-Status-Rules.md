
1. PENDING - Status is pending when customer is added to the system. Scenarios - 
   Case 1 : If the customer do not pay or issue with payment, the status will remain PENDING.
   Case 2 : Change status to ACTIVE once customer pays. 
   Case 3 : Renewals - At this point in time, customer has to re-register to get activated in the system when the status is PENDING. Once the account page is created where the user is given free access, they always have option to pay and use the library. 

2. ACTIVE - The status should remain active as long as the customer is active. 
3. EXPIRED - Status will change to EXPIRED immediately after the expiry date. Customer must pay within 7 days. Plan start date will be the next day of expiry date (not the payment date as the customer is continuing in the plan).
4. ONHOLD - After 7 days of expiry, the status gets changed to ONHOLD. Customer has to return the books at this time. 
   Case 1 : User returns the books and keep the account ONHOLD. Security deposit not to be refunded. When customer renews, plan start date will be paid date. 
   Case 2 : Customer does not pay & does not return the books - Follow-up for another week. If no response, CANCEL the membership and charge the customer from the security deposit. 
Case 3 : Customer returns the book and cancel the account - CANCEL & Refund the amount. 
5. CANCEL - ALL CANCEL membership has to re-register and pay 100 Rs for re-init.  
 
Related programs : 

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
