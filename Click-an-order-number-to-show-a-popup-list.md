### DashboardController.cs

Add a controller inside the DashboardController.cs such as:
`public ActionResult GetOrderReportByNum(string[] branchList, DateTime date, String orderNum)`
Pass the branchList, date, and orderNum parameter according to the requirements. Finally return a JSON results and pass the results to the view.

### Branch.cs
If `GetOrderReportByNum` has new variables representing columns of datatable being added (new calculated fields of BAQ), add them in the corresponding Models. 

`List<SalesOrder> eachOrder = rawArray.HasValues ? rawArray.ToObject<List<SalesOrder>>() : new List<SalesOrder>(); `

For this example, as this line shows the model is `<SalesOrder>`, then some new fields in the **Models/Branch.cs** should be added such as

`[Display(Name = "Unit Price")]`\
`[JsonProperty("Calculated_UnitPrice")]`\
`public decimal UnitPrice { get; set; }`

For `Calculated_CustPO` and string `CustPO`, the two words `CustPO` are better to be matched.

### dashboard.js

Find the place displaying `OrderNum` and add a `<div>` tag with `onclick` function to it.\
`'<th scope="row"><div class = "clickable" onclick="GetOrderReportByNumber(' + item.OrderNum + ');">' + item.OrderNum + '</div></th>'`

Then create the function `GetOrderReportByNumber(orderNum)` to use the ajax to get fetch data from the controller `GetOrderReportByNum` we have just created, note the `url: GetOrderReportByNum` there in the code below, which links to a variable in index.cshtml: `let GetOrderReportByNum = "@Url.Action("GetOrderReportByNum", "Dashboard")";`

```javascript
function GetOrderReportByNumber(orderNum) { 
    // set the loading modal to grey and text white 
    $("#loadingIndicator > div > div").css("background-color", "grey"); 
    $("#loadingIndicator > div > div > div > h5").css("color", "white");
    $("#loadSpin").removeClass('text-danger').addClass('text-white');
    loadingModal.show();
    $.ajax({
        type: "GET",
        url: GetOrderReportByNum,
        traditional: true,
        data: {
            branchList: branchList,
            date: dates.selectedDate.format("yyyy-mm-dd"),
            orderNum: orderNum
        },
        success: function (data) {
            console.log(data);
            eachOrderDetailsReport.show();
            createEachOrderDetailsTable(data);
            loadingModal.hide();
            // resume the loading modal
            $("#loadingIndicator > div > div").css("background-color", "white");
            $("#loadingIndicator > div > div > div > h5").css("color", "black");
            $("#loadSpin").removeClass('text-white').addClass('text-danger');
        },
        error: function (args) {
            notifyError(args);
        }
    });
}
```

Note these two lines are calling functions:
```javascript
eachOrderDetailsReport.show();
createEachOrderDetailsTable(data);
```

The first line is in the index.cshtml that shows the popup modal.
The second line is for creating datatables

```javascript
function createEachOrderDetailsTable(data) {
    // format the date here at first
    for (let item of data) {
        item.DateOrdered = new Date(item.DateOrdered.match(/\d+/)[0] * 1).format('yyyy-mm-dd');
        if (item.Branch == "MfgSys") item.Branch = "Burnaby";
    }

    $("#eachOrderDetailTable").dataTable({
        destroy: true,
        dom: '<"top row"<"col-md-6 mb-2"B><"col-md-6"f>>rtip',
        data: data,
        buttons: {
            buttons: [
                {
                    extend: 'pdf',
                    footer: true,
                    className: 'btn btn-primary',
                    orientation: 'landscape',
                    exportOptions: {
                        columns: ':visible:not(.no-export)'
                    },
                    customize: function (doc) {
                        doc.defaultStyle.fontSize = 8;
                        doc.styles.tableHeader.fontSize = 15;
                        doc.defaultStyle.alignment = 'center';
                    }
                },
                {
                    extend: 'excel',
                    footer: true,
                    className: 'btn btn-primary',
                    exportOptions: {
                        columns: ':visible:not(.no-export)'
                    }
                },
                {
                    extend: 'print',
                    footer: true,
                    className: 'btn btn-primary',
                    exportOptions: {
                        columns: ':visible:not(.no-export)'
                    },
                    customize: function (win) {
                        $(win.document.body).find('h1').text('E.Roko Distributers Ltd.').css('font-size', '1.2rem');
                        $(win.document.body).find('tfoot')
                            .css('display', 'table-row-group')

                        $(win.document.body).find('td').css('font-size', '.75rem');

                        $(win.document.body).find('tfoot').children().find('th')
                            .css('padding-left', '10px');

                        var css = '@page { size: landscape; }',
                            head = win.document.head || win.document.getElementsByTagName('head')[0],
                            style = win.document.createElement('style');

                        style.type = 'text/css';
                        style.media = 'print';

                        if (style.styleSheet) {
                            style.styleSheet.cssText = css;
                        }
                        else {
                            style.appendChild(win.document.createTextNode(css));
                        }

                        head.appendChild(style);
                    }
                },
                {
                    extend: 'pageLength',
                    className: 'btn btn-primary'
                }
            ],
            dom: {
                button: {
                    className: ''
                }
            }
        },
        columns: [
            { data: "Branch", title: "Branch" },                                    //0
            { data: "OrderNum", title: "Sales Order #" },                           //1
            { data: "DateOrdered", title: "Date Ordered" },                         //2
            { data: "ItemCode", title: "Item Code" },                               //3
            { data: "ItemCodeDescription", title: "Item Code Description" },        //4
            { data: "InvoiceNum", title: "Invoice #" },                             //5
            { data: "CustPO", title: "Cust. PO" },                                  //6
            { data: "Margin", title: "Margin(%)" },                                 //7
            { data: "QtyOrdered", title: "Qty Ordered" },                           //8
            { data: "UnitPrice", title: "Unit Price" },                             //9
            { data: "Amount", title: "Amount" },                                    //10
        ],
        columnDefs: [
            {
                targets: [9, 10],
                render: function (data, type, row, meta) {
                    return '<div class = "w-100 text-end">' + accounting.formatMoney(data) + '</div>';
                }
            },
            {
                targets: [7],
                render: function (data, type, row, meta) {
                    return '<div class = "w-100 text-left">' + accounting.toFixed(data, 2) + '</div>';
                }
            }
        ],
        responsive: true,
        lengthMenu: [[10, 25, 50, -1], [10, 25, 50, "All"]],
        responsive: true,
        initComplete: function (settings, json) {
            $(".dt-button.btn").removeClass("btn-secondary");
        }
    });
}
```

Note that we need to add new columns and remove old columns in the `column` list there.\
**Two places to format data for better displaying in view:**\
In the `columnDefs` we reformat some data. 

```javascript
targets: [7],
render: function (data, type, row, meta) {
       return '<div class = "w-100 text-left">' + accounting.toFixed(data, 2) + '</div>';
}
```


We also pre-format the data at the beginning of the function: 

```javascript
    for (let item of data) {
        item.DateOrdered = new Date(item.DateOrdered.match(/\d+/)[0] * 1).format('yyyy-mm-dd');
        if (item.Branch == "MfgSys") item.Branch = "Burnaby";
    }
```

### index.cshtml
Finally, we need to change some ids and the table format of html, make sure the number of columns for this and that of datatable in the **dashboard.js** file above should match:

```html
<div class="modal fade" id="eachOrderDetailReport" tabindex="-1">
        <div class="modal-dialog modal-dialog-scrollable modal-xl modal-fullscreen-lg-down" style="max-width:80vw;">
            <div class="modal-content">
                <div class="modal-header">
                    <h5 class="modal-title" id="eachOrderDetailReportLabel"></h5>
                    <button type="button" class="btn-close" data-bs-dismiss="modal" aria-label="Close"></button>
                </div>
                <div id="SO-modal-body-header" class="p-2 border-bottom">
                </div>
                <div class="modal-body" id="SO-modal-body">
                    <div id="eachOrderDetailTableWrapper">
                        <table id="eachOrderDetailTable" class="table table-striped table-responsive table-bordered table-sm display table-hover" style="width:100%;">
                            <thead class="table-light">
                                <tr>
                                    <th scope="col">Branch</th>
                                    <th scope="col">Sales Order #</th>
                                    <th scope="col">Date Ordered</th>
                                    <th scope="col">Item Code</th>
                                    <th scope="col">Item Code Description</th>
                                    <th scope="col">Qty Ordered</th>
                                    <th scope="col">Margin(%)</th>
                                    <th scope="col">Invoice #</th>
                                    <th scope="col">Cust PO</th>
                                    <th scope="col">Unit Price</th>
                                    <th scope="col">Amount</th>
                                </tr>
                            </thead>
                            <tbody>
                            </tbody>
                        </table>
                    </div>
                    @* Dynamically load the data and place it into this Div *@
                </div>
                <div class="modal-footer">
                    <button type="button" class="btn btn-secondary" data-bs-dismiss="modal">Close</button>
                </div>
            </div>
        </div>
    </div>
```

With these two lines added:

```html
var eachOrderDetailsReport = new bootstrap.Modal(document.getElementById('eachOrderDetailReport'), {});
let GetOrderReportByNum = "@Url.Action("GetOrderReportByNum", "Dashboard")";
```

for the aforementioned two lines in dashboard.js
```javascript
eachOrderDetailsReport.show();
createEachOrderDetailsTable(data);
```

