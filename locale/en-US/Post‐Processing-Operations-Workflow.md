The Crédit Agricole Magento 2 Extension supports

  * payment cancelation (void),
  * full amount capture and refund,
  * partial capture and partial refund.


## Voiding a Payment

After successful payment with payment action **Authorization,** payments may be voided.

1. On your Magento 2 admin panel select **Sales/Orders.** A list of all orders is shown:
  ![Voiding](img/Credit_Agricole_Post_Processing_1.png) </br>

2. Click **View** to open the order you want to void.

3. On the **Order & Account Information** page click **Void:**
  [![Voiding_3](img/thumbs/Credit_Agricole_Voiding_3_ed_scal.png)](img/Credit_Agricole_Voiding_3_ed.png)</br>

4. A popup window is displayed - confirm your action.
  ![Voiding_4](img/Credit_Agricole_Voiding_4_ed.png)</br>

5. Have a look at the **Transactions.** The **Transaction Type** should have changed to **Void:**
  [![Voiding_5](img/thumbs/Credit_Agricole_Voiding_5_ed_scal.png)](img/Credit_Agricole_Voiding_5_ed.png)</br>

    *Note: Only the transaction is voided. The stock remains unaffected.*

6. If needed, restore the stock by canceling the order. </br>Return to the **Order & Account Information** page and click **Cancel:**
  [![Voiding_6](img/thumbs/Credit_Agricole_Voiding_6_ed_scal.png)](img/Credit_Agricole_Voiding_6_ed.png)</br>


## Capturing a Payment
After successful payment with payment action **Authorization,** the payment is not captured/invoiced yet.
To capture the payment manually, you have to create an invoice for your order:  

1. On your Magento 2 admin panel select **Sales/Orders.** A list of all orders is shown:  
  ![PostPro_Step1](img/Credit_Agricole_Post_Processing_1.png) </br>

2. Click **View** to open the order you want to capture.  

3. On the **Order & Account Information** page click **Invoice:**
  [![Capturing_3](img/thumbs/Credit_Agricole_Capturing_3_ed_scal.png)](img/Credit_Agricole_Capturing_3_ed.png)</br>

4. For a partial-capture, update specific items to the desired quantity.

5. From the **Amount** dropdown list select **Amount: Capture Online** and click **Submit Invoice:**  
  [![Capturing_5](img/thumbs/Credit_Agricole_Capturing_5_ed_scal.png)](img/Credit_Agricole_Capturing_5_ed.png)</br>

    *Note: Make sure to always select **Capture Online.** **Capture Offline** will only decrease your stock without triggering payment.*

6. After successful online capture, the invoice status should be labeled as **Paid** on the **Invoices** page:
  [![Capturing_6](img/thumbs/Credit_Agricole_Capturing_6_ed_scal.png)](img/Credit_Agricole_Capturing_6_ed.png)</br>

## Refunding a Payment

Captured/invoiced payments can be refunded via **Credit Memo.** Credit memo creation should be done in the payment specific invoice, otherwise the credit memo will not be processed via Crédit Agricole Payment Processing Gateway but offline.

1. On your Magento 2 admin panel select **Sales/Invoices.** A list of all invoices is shown:
  ![Refunding](img/Credit_Agricole_Refunding_ed.png) </br>

2. Click **View** to open the invoice you want to refund.

3. On the **Order & Account Information** page click **Credit Memo.**
  [![Refunding_3](img/thumbs/Credit_Agricole_Refunding_3_ed_scal.png)](img/Credit_Agricole_Refunding_3_ed.png)</br>

4. For a partial-refund, update specific items to the desired quantity.

5. For captured/invoiced payments, a **Refund** button should be available:
  [![Refunding_5](img/thumbs/Credit_Agricole_Refunding_5_ed_scal.png)](img/Credit_Agricole_Refunding_5_ed.png)</br>

    *Note: Make sure to always select **Refund.** **Refund Offline** will affect your stock without triggering cash flow.*

6. After successful online refund, the credit memo status should be labeled as **Refunded** on the **Credit Memos** page:
  [![Refunding_6](img/thumbs/Credit_Agricole_Refunding_6_ed_scal.png)](img/Credit_Agricole_Refunding_6_ed.png)</br>
