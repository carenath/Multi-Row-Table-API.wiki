Welcome to the Multi-Row-Table-API wiki!

This project was created to provide an API to assist in parsing ServiceNow's new Multi-Row Variable Set tables.  The goal of this project was to create simple and quick means by which to iterate the contents of the new variable sets.  While there are [out of box methods](https://docs.servicenow.com/bundle/london-application-development/page/script/server-scripting/concept/c_ScriptableServiceCatalogVariables.html) to parse the Multi-Row Variable Sets, this custom API has proven quicker for the purpose of coding automation which necessitates quick indexing of specific rows and columns.  This API has been built using the scope app framework, as a result it will need to be deployed as such.


Original Table being demonstrated :
[[/images/TableRows.PNG | Image of source table]]

***

* API Name : "**MultiRowTableHelper**"
    * Invocation : 
        ```
        javascript var myMRVS = new MultiRowTableHelper(RITMSysID, VarSetSysID);
        ```
    * Methods : 
        * **getTableRows()**
            * Description :
                * Collects and returns the table rows in a JSON Object.
            * Invocation :
                ```javascript 
                var myMRVSRows = myMRVS.getTableRows();
                gs.info(JSON.stringify(myMRVSRows));
                gs.info(myMRVSRows[0].field1);
                ```
            * Output :
                ```
                x_2353_multi_row_v:
                ```
                ```json
                    [{
                        "ipaddress": "Thing1",
                        "field2": "Braaaaaaaaaaaaaaiiiiiiiiiinnnnsss",
                        "field1": "Braains"
                    }, {
                        "field1": "Graaiins....",
                        "name": "Thing2",
                        "field2": "Graaaaaaaaaaaaaaaaaiiiiiiiiiiiinnnnnnnnnssssssssss"
                    }]
                ```
                ```
                x_2353_multi_row_v: Braains
                ```
        * **getTableColumns()**
            * Invocation :
                ```javascript
                gs.info(myMRVS.getTableColumns());
                ```
            * Output :
                * Array of Column Names :
                    ```
                    x_2353_multi_row_v: name,field2,field1
                    ```
        * **getTableSize()**
            * Invocation : 
                ```javascript
                    gs.info(myMRVS.getTableSize());
                ```
            * Output : 
                ```
                x_2353_multi_row_v: 2
                ```
