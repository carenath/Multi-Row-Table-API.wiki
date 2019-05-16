Welcome to the Multi-Row-Table-API wiki!

This project was created to provide an API to assist in parsing ServiceNow's new Multi-Row Variable Set tables.  The goal of this project was to create simple and quick means by which to iterate the contents of the new variable sets.  While there are [out of box methods](https://docs.servicenow.com/bundle/london-application-development/page/script/server-scripting/concept/c_ScriptableServiceCatalogVariables.html#d1129386e133) to parse the Multi-Row Variable Sets, this custom API has proven quicker for the purpose of coding automation which necessitates quick indexing of specific rows and columns.  This API has been built using the scoped app framework, as a result it will need to be deployed as such.


Original Table being demonstrated :
[[/images/TableRows.PNG | Image of source table]]

***

* API Name : "**MultiRowTableHelper**"
    * Invocation : 
        ```javascript
        var myMRVS = new MultiRowTableHelper(RITMSysID, VarSetSysID);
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
                ```yaml
                    [{
                        "name": "Thing1",
                        "field2": "Braaaaaaaaaaaaaaiiiiiiiiiinnnnsss",
                        "field1": "Braains"
                    }, {
                        "field1": "Graaiins....",
                        "name": "Thing2",
                        "field2": "Graaaaaaaaaaaaaaaaaiiiiiiiiiiiinnnnnnnnnssssssssss"
                    }]
                ```
                ```
                Braains
                ```
        * **getTableColumns()**
            * Description :
                * Collects and returns the tables columns.
            * Invocation :
                ```javascript
                gs.info(myMRVS.getTableColumns());
                ```
            * Output :
                * Array of Column Names :
                    ```
                    name,field2,field1
                    ```
        * **getTableSize()**
            * Description :
                * Returns the number of rows in the table.
            * Invocation : 
                ```javascript
                gs.info(myMRVS.getTableSize());
                ```
            * Output : 
                ```
                2
                ```
