To connect the **TravelExpenses** app target in the repository to the sample **saptravelexpense** service, you must configure the mobile application in SAP Cloud Platform mobile services.  You may login to the mobile services cockpit directly for the setup, but it is also instructive to use the Assistant to create the configuration, while generating a template app for navigating the service.

## Add mobile services account to Assistant

You can always access **Accounts** by clicking on the 'gear' icon in the home screen of the Assistant to get to the **Settings** menu.  But, it is much simpler to setup the account by launching a link from the Mobile Services cockpit **Important Links** page.   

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

![](https://user-images.githubusercontent.com/377404/42200219-1259c97a-7e47-11e8-973e-e81c8dac3983.png)

Give the new account a name:  **Neo Trial**, and choose *SAML* authentication.

> Basic authentication is also valid, but requires that you maintain your password changes in the future.

![](https://user-images.githubusercontent.com/377404/42200220-127571ac-7e47-11e8-8bc5-4c38e7717b05.png)

On success, you may close the Accounts window.

## Create new Xcode project with Assistant

In the home screen of the Assistant, click the '+' button in the upper right to start a new xcode project.  On the **Project Properties** screen, select a product name:  **Entity Viewer**, and click **Next**.

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/ProjectProperties.png)

On the **Cloud Configuration** screen, select the target Mobile Services Account from the dropdown.  In the Create form below
* **Name**: **SAP Travel Expense**
* **Application Identifier**:  **com.sample.saptravelexpense** 
* **Authentication Type**:  **No Authentication**

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/CloudConfiguration.png)

On the **OData Services** screen, click the '+' button to add a **New Destination**.  In the **Create New Destination** form on the **General** tab, select a Destination name:  **saptravelexpense**.

Enter the root URL of the **saptravelexpense** Java Application deployed in the [Install SAPTravelExpense.war tutorial](https://github.com/SAP/fiori-for-ios-workshop/wiki/Install-SAPTravelExpense-war#odata-root)

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/Destination_general.png)

Explore the **Advanced destination options**, and ensure that the Proxy type is set to **Internet**, and URL rewrite mode is set to **Rewrite URL**.

Before clicking OK, switch to the **Authentication** tab.  Pick **No Authentication** from the Authentication Type drop-down.  

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/Destination_authentication.png)

Now, it is ok to click **OK**, then click **Next** on the OData Services screen.

On the **Optional Features** screen, leave the default options checked, except:  switch the OData Provider to **Use Offline OData**.

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/OptionalFeatures_1.png)
![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/OptionalFeatures_2.png)

Click **Finish**.  An activity indicator will spin for several seconds, then a new Xcode application project will launch.

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/GeneratedApp.png)

## Run the generated project

To run the generated project, select a simulator, or, to run on device, select a **Development Team** in the target **Signing** settings.

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/SetDevTeam.png)

You should go through the generated onboarding screens, then see a table view listing the collections in the **saptravelexpense** schema.

![](https://user-images.githubusercontent.com/377404/42200447-1dc68fcc-7e48-11e8-9151-33090acf4716.png)
