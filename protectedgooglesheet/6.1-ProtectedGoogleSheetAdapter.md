# ProtectedGoogleSheets

The ProtectedGoogleSheets adapter can be used to get data from a protected Google Sheets document. 

## Usage

Getting mapped data is fairly straight forward. Create a priovider, get the data and map it with the SheetMapper:

```
var provider = new SheetToObjects.Adapters.ProtectedGoogleSheets.SheetProvider();
            var sheetData = await provider.GetAsync("secret.json",
                                                    "Document name",
                                                    "Sheet ID",
                                                    "Range");

            var sheetMapper = new SheetMapper().AddConfigFor<EpicTrackingModel>(cfg => cfg
                        .MapColumn(column => column.WithColumnLetter("A").MapTo(m => m.SprintNumber))
                        .MapColumn(column => column.WithColumnLetter("B").MapTo(m => m.SprintName))
                        .MapColumn(column => column.WithColumnLetter("C").MapTo(m => m.StoryPointsCompleted))
                        .MapColumn(column => column.WithColumnLetter("D").MapTo(m => m.TotalCompleted))
                        .MapColumn(column => column.WithColumnLetter("E").MapTo(m => m.ForecastNormal))
                        .MapColumn(column => column.WithColumnLetter("F").MapTo(m => m.ForecastHigh))
                        .MapColumn(column => column.WithColumnLetter("G").MapTo(m => m.ForecastLow))
                        .MapColumn(column => column.WithColumnLetter("H").MapTo(m => m.Scope))
                                                                               );

            var data = sheetMapper.Map<EpicTrackingModel>(sheetData);
            
```            

## Enable security for the Google Sheet

 The steps to create a protected sheet:

* Create a Google Sheet

* Enable the Google Sheets Api in the [developers console](https://console.cloud.google.com/)

[![Google Console](./google_console.png)](./google_console.png)

* Download a json file with the credentials

[![Secret 1](./secret_1.png)](./secret_1.png)

[![Secret 2](./secret_2.png)](./secret_2.png)

* Add the json file to your project and make sure to set the "Copy to output directory" to "Copy Allways":

[![Copy allways](./copy_allways.png)](./copy_allways.png)

* Add the email address from the secret.json to the Google Sheets document

[![Permissions 1](./permissions_1.png)](./permissions_1.png)

[![Permissions 2](./permissions_2.png)](./permissions_2.png)

