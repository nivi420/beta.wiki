
1. PENDING - Status is pending when customer is added to the system. Scenarios - 
   Case 1 : If the customer do not pay or issue with payment, the status will remain PENDING.
   Case 2 : Change status to ACTIVE once customer pays. 
   Case 3 : Renewals - At this point in time, customer has to re-register to get activated in the system when the status is PENDING. Once the account page is created where the user is given free access, they always have option to pay and use the library. 

2. ACTIVE - The status should remain active as long as the customer is active. 
When customer is renewing while in active status, the renewal is effective from the next day of expiring the membership.
Reminders to be sent 7, 3 ,1 days before and on the expiry date to renew the membership. 

3. ONHOLD - Status will change to ONHOLD immediately after the expiry date. Customer has to return the books at this time. 
   Case 1 : User returns the books and keep the account ONHOLD. Security deposit not to be refunded. When customer renews, plan start date will be paid date. 
   Case 2 : Customer does not pay & does not return the books - Follow-up for another week. If no response, CANCEL the membership and charge the customer from the security deposit. 
Case 3 : Customer returns the book and cancel the account - CANCEL & Refund the amount. 

5. CANCEL - ALL CANCEL membership has to re-register and pay 100 Rs for re-init (to be re-visited)
 
Related programs : 

custStatus.php to do - 
1. change the status from ACTIVE to ONHOLD on the date of expiry.
2. Identify customers for which the plan is expiring in next 7 days. Send reminder to pay. 
3. Change account from ACTIVE to ONHOLD and then to CANCEL based on the rules. 
 
signup.php to do - 
If customer status is PENDING, update the same cust id. Check what happened to the previous payment id. If it is still pending ( depending on what logic is put in response handler), update the same payment id or create new payment id. 

EXPIRED - Show notification that the user already exists, show the login page (No need to do it now, but later logic). payment as per rules. 
SUSPEND - Show notification that the user already exists, show the login page (No need to do it now, but later logic). payment as per rules. 
CANCEL - Show notification that the user already exists, show the login page (No need to do it now, but later logic). payment as per rules. 

In payment Table - need a field for status if renewal plans are changed.
planmaster - include field for identifying plan type by including renewal or register or both. Some plans might be for both or somemight be just for register/renewal. program to check this plan based on membership status 

Change SELF & FEDEX in plan table and associated programs.

Looks like security deposit & one time charge has to be moved out of plan. 
Calculate all these amounts separately. 

All these require unique email id.

response handler - 
Check if the status is aborted/failure - what status to be updated. 
