## Export SAP SDK Frameworks
Launch the Assistant. From the SAP Cloud Platform SDK for iOS Assistant menu, choose the Export Frameworks item to install the SDK frameworks to the /frameworks directory in the local repository.


## Run the Reference App
To point the reference application to the newly-created configuration, edit the following properties in AppDelegate.swift.

let TRIALACCOUNT: String = <#My Trial Account Name#> // e.g.: "i826181trial"
let APPLICATIONID: String = <#My Application ID#> // "com.sap.expense"
let DESTINATION: String = <#My Destination Name#> // "com.sap.expense" (does not need to match APPLICATIONID)
Then, you should be able to build & run.
