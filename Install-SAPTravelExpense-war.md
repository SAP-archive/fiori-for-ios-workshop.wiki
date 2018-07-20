# Install Sample Backend

This guide will help you install the **SAPTravelExpense.war**.

1.	Open the SAP [Cloud Platform cockpit](https://account.hanatrial.ondemand.com/cockpit)

2.	Select the **Neo Trial** Infrastructure ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/NeoTrial.png)

3.	In the left navigation, explore the tabs to navigate to **Applications > Java Applications** ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplications_deploy.png)

4.	Click on **Deploy Application**, to deploy the sample backend application.  An Update Application form will display.

5.	On the **Update Application undefined** form, set the following properties:
    
    a) **WAR File Location**:  Select the **SAPTravelExpense.war** in the root of the repository. 
    
    b) **Application Name**:  **saptravelexpense**
    
    c) **Runtime Name**: **Java Web Tomcat 8**

    > Other defaults may remain untouched.

![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/UpdateApplication.png)

6.	On successful deployment, you'll be prompted to start the service in order to activate it.  Click on **Start** to start the OData service.  
![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/UpdateApplication_success.png)

    This takes ~ 1 minute, and when complete, the service state for the application will reflect **Started**.
![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplications_started.png)

7.  Click the link for the **saptravelexpense** Java Application, to navigate to the **Overview** page for the application.   Under **Application URLs**, click the url link beginning with `https://saptravelexpense<#...#>`.  ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplication_overview.png)

8.	Once status shows **Started**, click on the Applications URL to launch the OData root

9.	The OData Root should open in a new tab:  ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/ServiceRoot.png)