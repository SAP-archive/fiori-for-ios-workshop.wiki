# Install Sample Backend

This guide will help you install the **SAPTravelExpense.war**.

### Logon to SAP Cloud Platform
Open the SAP [Cloud Platform cockpit](https://account.hanatrial.ondemand.com/cockpit)

### Switch to the Neo Cloud
Select the **Neo Trial** Infrastructure ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/NeoTrial.png)

### Java Applications
In the left navigation, explore the tabs to navigate to **Applications > Java Applications** ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplications_deploy.png)

### Upload the Backend war
Click on **Deploy Application**, to deploy the sample backend application.  An Update Application form will display.
On the **Update Application undefined** form, set the following properties:
    
    a) **WAR File Location**:  Select the **SAPTravelExpense.war** in the root of the repository. 
    
    b) **Application Name**:  **saptravelexpense**
    
    c) **Runtime Name**: **Java Web Tomcat 8**

    > Other defaults may remain untouched.

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/UpdateApplication.png)

### Start the Travel Expense Service
On successful deployment, you'll be prompted to start the service in order to activate it.  Click on **Start** to start the OData service.  
![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/UpdateApplication_success.png)

This takes ~ 1 minute, and when complete, the service state for the application will reflect **Started**.
![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplications_started.png)

### Launch the Travel Expense Service
Once status shows **Started**, click on the Applications URL to launch the OData root
Click the link for the **saptravelexpense** Java Application, to navigate to the **Overview** page for the application.   Under **Application URLs**, click the url link beginning with `https://saptravelexpense<#...#>`.  ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplication_overview.png)

### OData Root
The OData Root should open in a new tab:  ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/ServiceRoot.png)