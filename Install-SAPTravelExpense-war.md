This guide will help you install the **SAPTravelExpense.war**.

1.	Open the SAP [Cloud Platform cockpit](https://account.hanatrial.ondemand.com/cockpit)
2.	Select the Neo Trial Infrastructure
3.	Open the **Java Applications** ![](AppleSAP.fld/image001.png)
4.	Click on **Deploy applications** to deploy the OData Backend
5.	Select the **SAPTravelExpense.war** in the root of the repository.  Set **Runtime** to **Java Web Tomcat 8**.  ![](AppleSAP.fld/image002.png)
6.	Once the Backend is uploaded, click on **Start** to start the OData service.  This takes ~ 1 minute, and when complete, the service state will reflect **Started**.
![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplications_started.png)
7.  Click the link for the **saptravelexpense** Java Application, to navigate to the **Overview** page for the application.   Under **Application URLs**, click the url link.  ![](https://raw.githubusercontent.com/wiki/SAP/fiori-for-ios-workshop/images/JavaApplication_overview.png)
8.	Once status shows **Started**, click on the Applications URL to launch the OData root
9.	The OData Root should open in a new tab:  ![](AppleSAP.fld/image005.png)
