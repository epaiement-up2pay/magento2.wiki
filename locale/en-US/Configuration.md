## Configure a Payment Method

1. Select **Stores/Configuration:**
  ![Configure_1](img/Credit_Agricole_Admin_Panel_Level1_full_config1.png)</br>

2. Go to **Sales** and scroll down to **Payment Methods:**
  ![Configure_2](img/Credit_Agricole_Admin_Panel_Level1_full_config2.png)</br>

3. Select the payment method you want to configure (e.g. Crédit Agricole PayPal).


### Minimum Configuration Options
* **Enable/Disable** payment method.
* **Merchant Account ID (MAID):**  
Enter the **MAID** as provided in your Crédit Agricole contract. You receive a unique **MAID** for each payment method.
* **Secret Key:**  
Enter the **Secret Key** as provided in your Crédit Agricole contract. You receive a unique **Secret Key** for each payment method.
* **Title:**  
Name of payment method as displayed during checkout.
* **Sort order:**</br>
Determines the order in which the payment methods are displayed to the consumer.
The higher the number, the further down the payment method will be displayed.
* **Credentials (Username, Password)** for Crédit Agricole server connection (Crédit Agricole Payment Gateway):  
  * For [going live](Going-Live), you will receive credentials after having concluded a Crédit Agricole contract.  
  * Click [here](Testing) for test credentials.


### Authorization and Purchase
Two payment actions are generally available:

* **Authorization:** The amount will be authorized only. You need to capture it manually later.
* **Purchase:** The amount will be deposited immediately and automatically.

Depending on the payment method, you can execute either:

* **Authorization** and **Purchase,** or
* **Authorization** only, or
* **Purchase** only.

For further payment-method-specific configuration, go to the respective payment method configuration page.

 ### Payment Method Logos
 The Crédit Agricole Magento 2 Extension is equipped with default images of payment method logos/icons. You can replace them with your own payment method images:

 1. **Requirement:** The Crédit Agricole Magento 2 Extension must be [installed](Installation) on your server.
 2. On your server, go to your Magento 2 installation directory.
 3. Go to the ``view``/``frontend``/``web``/``images`` subfolder.
 4. Replace the logos/icons there with your own.
    - Use the same names as for the default images.  
    - Format of images must be ``.png``.  
    - You can find the default images in the [Crédit Agricole Magento 2 Extension Repository](https://github.com/epaiement-up2pay/magento2/tree/master/view/frontend/web/images).

> _A subsequent update of the Crédit Agricole Magento 2 Extension overwrites all customized images with the latest standard version._  
> _After an update you have to change your payment method logos/icons again._
