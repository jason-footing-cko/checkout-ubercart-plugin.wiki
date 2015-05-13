## Add-on Installation
* Drupal Version: 7.x
* Commerce Version: 7.x

### Download File

Download or clone the extension from [Github](https://github.com/CKOTech/checkout-drupalcommerce-plugin) and upload the content to 
\[drupal directory]\sites\all\modules\ 

## Admin configuration
In Admin interface, go to Modules > Commerce (contrib), enabled **Checkout.com GW3**.
![](https://github.com/CKOTech/checkout-drupalcommerce-plugin/blob/documentation/images/moduleinstalled.jpg) 

Once Checkout.com GW3 module has been enabled, go to Store > Configuration > Payment methods and find **Credit / Debit cards (Checkout.com)** and enabled the payment method rules.

Click on the edit button to edit settings

![](https://github.com/CKOTech/checkout-drupalcommerce-plugin/blob/documentation/images/payment.jpg)
 
To configure your Checkout.com payment module, edit the below fields

![](https://github.com/CKOTech/checkout-drupalcommerce-plugin/blob/documentation/images/settings.jpg)
 
1. Enter the **private key** and **publishable key** from Checkout.com. (These details will be provided to you by your account manager.)

2. Select The Transaction method:

     i. **Authorize Only** – transactions is authorize only; the merchant needs to capture transaction on the Checkout.com reporting backend.

     ii. **Authorize and Capture** – transaction is authorized and captured instantly.

3. Set gateway auto capture time. (Default 0).

4. Select Method type:

    i. **Yes** to enabled PCI

    ii. **No** to enabled Checkout JS

## Use Checkout Payment method for checkout
After Checkout.com GW3 module has been set up to use, in payment information page, customers will now be able to choose Checkout.com as a valid payment method.
 
Checkout JS enabled -------------------------------------- PCI enabled	

![](https://github.com/CKOTech/checkout-drupalcommerce-plugin/blob/documentation/images/jsvspci.jpg)


**Checkout JS enabled**

After User clicked the button **Continue to next step** the Checkout js iframe pop out and user is prompted to input his card details.

![](https://github.com/CKOTech/checkout-drupalcommerce-plugin/blob/documentation/images/iframe.jpg)

After successful payment, the customer is redirected to success checkout page.

> ![](https://github.com/CKOTech/checkout-drupalcommerce-plugin/blob/documentation/images/success.jpg)


After successful payment, in the Drupal Commerce admin interface, the order status will change to Pending, the order status will change to completed after it has been captured on the payment gateway automatically.

![](https://github.com/CKOTech/checkout-drupalcommerce-plugin/blob/documentation/images/admin.jpg)
