## Export SAP SDK Frameworks
Launch the Assistant. From the SAP Cloud Platform SDK for iOS Assistant menu, choose the Export Frameworks item to install the SDK frameworks to the /frameworks directory in the local repository.

![image015](https://user-images.githubusercontent.com/28980634/43195824-7919c37e-9006-11e8-911b-b7c879164b27.png)

## Run the Reference App
To point the reference application to the newly-created configuration, edit the following properties in AppDelegate.swift. The correct values can be found in the SAP Cloud Platform mobile services view by opening the Application details in the cockpit.

![image016](https://user-images.githubusercontent.com/28980634/43203942-d61c9ff6-901f-11e8-8eb0-0df7b2e6c62b.png)

 ```swift
 let TRIALACCOUNT: String = <#My Trial Account Name#> // e.g.: "i826181trial"	 let TRIALACCOUNT: String = <#My Trial Account Name#> // e.g.: "i826181trial"
 let APPLICATIONID: String = <#My Application ID#> // "com.sap.expense"	 let APPLICATIONID: String = <#My Application ID#> // "com.sap.expense"
 let DESTINATION: String = <#My Destination Name#> // "com.sap.expense" (does not need to match APPLICATIONID)	 let DESTINATION: String = <#My Destination Name#> // "com.sap.expense" (does not need to match APPLICATIONID)
 ```
Then, you should be able to build & run.
