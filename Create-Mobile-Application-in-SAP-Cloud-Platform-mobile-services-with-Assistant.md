To connect the **TravelExpenses** app target in the repository to the database you just setup, the last step is to configure the mobile application in SAP Cloud Platform mobile services.  You may login to the mobile services cockpit directly for the setup, but it is also informative to use the Assistant to create the configuration, while generating the scaffolding code for a new app on the service.

## Add mobile services account to Assistant


The fastest way to setup the account by launching a link from the Mobile Services cockpit **Important Links** page.   

Login to SAP Cloud Platform, and navigate to the Mobile Services overview page, named **Development & Operations, std**  

> Search for the string: `operation` to filter

![screen shot 2018-07-02 at 9 16 28 pm](https://user-images.githubusercontent.com/377404/42200041-69758664-7e46-11e8-9df3-ef2235aa1da7.png)


In the **Take Action** list, click **Go to Service** to go to the cockpit.
![screen shot 2018-07-02 at 9 16 35 pm](https://user-images.githubusercontent.com/377404/42200063-7d63ae76-7e46-11e8-82f5-4062f264c689.png)

![screen shot 2018-07-02 at 9 16 58 pm](https://user-images.githubusercontent.com/377404/42200064-7d7f02d4-7e46-11e8-9303-1c2818decaa8.png)

In the bottom left of the page, click on the **Important Links** tab.  

![screen shot 2018-07-02 at 9 17 08 pm](https://user-images.githubusercontent.com/377404/42200065-7d9832a4-7e46-11e8-9869-b5cf6d362bf7.png)

In section of the page entitled **SAP Cloud Platform SDK Tools**, click the link named **Importing URLs directly (only supported by iOS Assistant)**.  

You'll be prompted by a modal: "Do you want to allow this page to open "SAP Cloud Platform SDK for iOS Assistant?".

![screen shot 2018-07-02 at 9 17 13 pm](https://user-images.githubusercontent.com/377404/42200066-7db1476c-7e46-11e8-8a57-ba52c8424e5b.png)

Click **Allow**, and the connection URLs will be imported into a new Account form in the Assistant.  

![](https://user-images.githubusercontent.com/28980634/46350397-f7b22580-c654-11e8-9e3e-1caa99baf740.png)


Give the new  a name:  **Neo Trial**, and choose *SAML* authentication.

> Basic authentiaccountcation is also valid, but requires that you maintain your password changes in the future.

![](https://user-images.githubusercontent.com/28980634/46350396-f7b22580-c654-11e8-8313-283eec510d0a.png)
If you choose Basic, supply the username & password that you use to authenticate to SAP Cloud Platform.  If you choose SAML, you'll be prompted to enter credentials later, when interacting with the SAP Cloud Platform services.

On success, you may close the **Accounts** window.

## Create new Xcode project with Assistant

In the home screen of the Assistant, click the 'create new' button to create a new Project. Next select "Create New Application" to create the mobile services configuration for this sample Applications. Now select the account you just connected and click **Next**.
![](https://user-images.githubusercontent.com/28980634/46350624-8030c600-c655-11e8-8694-bf3bb2c16efe.png)

 On the **Application Details** screen, select a product name:  **TE Scaffolding**, pick an Application Name: **Travel Expense Scaffolding**, and Application Identifier:  **com.sap.expense**.  Select Authentication Type:  **No Authentication**.

![](https://user-images.githubusercontent.com/28980634/46354829-d6a30200-c65f-11e8-9d2d-93a0414821a7.png)


On the **Destination** screen, click the **Add new** button to add a **New Destination**.  In the **Add Destination** form select a Destination name:  **expensedb**.

Enter the Backend URL of the OData root service, that was validated above:  

example: https://saptravelexpenspXXXXXXXXXXtria.hanatrial.ondemand.com/SAPTravelExpense

![](https://user-images.githubusercontent.com/28980634/46355123-7b254400-c660-11e8-8fe3-68c6b14bd736.png)

Ensure that the Proxy type is set to **Internet**, pick **No Authentication** from the Authentication Type drop-down, and URL rewrite mode is set to **Rewrite URL**.

Click **Save**, to create the destination and than **Next** to open the Features screen

On the **Features** screen, leave the default options checked, except:  switch the OData Provider to **Use Offline OData**.

![](https://user-images.githubusercontent.com/28980634/46355518-3ea61800-c661-11e8-8a91-bdbc6ef5e413.png)

Click **Next** to open the Xcode Project screen. 
On the Xcode Project screen enter a Product name for the project: **TravelExpense**

![](https://user-images.githubusercontent.com/28980634/46355697-9fcdeb80-c661-11e8-9383-fc64002459ee.png)

Click **Finish**.  An activity indicator will spin for several seconds, then a new Xcode application project will launch.

![](https://user-images.githubusercontent.com/377404/42200228-1348f112-7e47-11e8-96b5-bc05179f8421.png)

## Run the generated project

To run the generated project, select a simulator, or, to run on device, select a **Development Team** in the target **Signing** settings.

![](https://user-images.githubusercontent.com/377404/42200381-d0978256-7e47-11e8-8106-23864ffb15ca.png)

You should go through the generated onboarding screens, then see a table view listing the collections in the travel expense schema.

![](https://user-images.githubusercontent.com/377404/42200447-1dc68fcc-7e48-11e8-9151-33090acf4716.png)

You can always access **Accounts** by clicking on the `manage Accounts` button in the home screen of the Assistant to get to the **Settings** menu. 