The Stock Application makes a REST call into the [iextrading API](https://iextrading.com/developer/docs/#getting-started) to retrieve a list of the top gainers, losers, and a user-defined list of stocks. Daily trade information is retrieved by making a request to the chart endpoint.

## Gainers, Losers

The Gainers and Losers panes show the top gainers and top losers from the last day of trading. The data is retrieved from the [list](https://iextrading.com/developer/docs/#list) endpoint and is used as the data source for the gainers and losers ViewBoxes.

### gainers ViewBox
 - Data source defined as a REST API.
 - Given the URL for the [gainers](https://api.iextrading.com/1.0/stock/market/list/gainers?displayPercent=true) endpoint:

`https://api.iextrading.com/1.0/stock/market/list/gainers?displayPercent=true`

### losers ViewBox
 - Data source defined as a REST API.
 - Given the URL for the [losers](https://api.iextrading.com/1.0/stock/market/list/losers?displayPercent=true) endpoint:

`https://api.iextrading.com/1.0/stock/market/list/losers?displayPercent=true`

 - ViewBox Layout built using the List Container then converted to HTML so that custom 
classes could be applied to individual fields.
 - The _AARow item handles the click event to get the data from the selected ViewBox row and populate the Stock Details & Chart

## My Portfolio

My Portfolio displays a list of stocks, determined from the ticker symbols in the MY_STOCKS text box. Tickers in the text box must be comma-separated. Eg:

`KORS,XEC,ALB,SO,CVS,REGN,BSX,NWL`

Ticker symbols can be added or removed at run time. When the list of tickers has changed and the MY_STOCK text box loses focus, the custom ViewBox is repopulated with the data for the ticker symbols listed in he MY_STOCK text box.

Up to 100 tickers can be entered in the MY_STOCKS text box, the maximum number of symbols that can be supplied to the [iextrading batch](https://iextrading.com/developer/docs/#batch) endpoint.

### custom ViewBox
 - Data source defined as REST API with one argument.
 - The [batch](https://iextrading.com/developer/docs/#batch) endpoint is used to retrieve the data:

`https://api.iextrading.com/1.0/stock/market/batch?types=quote&symbols=:SYMBOLS&displayPercent=true`

 - The SYMBOLS argument is populated with the value of the MY_STOCK text box.
 - An Xbasic Function is used to post-process the data returned form the endpoint to extract the quote data for each symbol in the result into an array.

```
function flattenTickers as c (e as p)
    dim json as c = ""
    dim jso as extension::JSON
    jso.setJson(e.JSON)
    dim index as n = 0
    dim count as n = jso.getLength()

    for index = 0 to count-1
        dim jsf as extension::JSON
        jsf = jso.getIndexed(index).getIndexed(0)
        json = json + jsf.getJson() + crlf()
    next

    json = "["+crlf_to_comma(json)+"]"

    flattenTickers = json
end function
```

## Stock Details

### Details ViewBox

#### Creating the Arrows

The up<span style="position:relative;border-style:solid;border-width:0 5px 10px;border-color:#336913 transparent;top:-13px;margin: 0 5px;"></span>&nbsp;and down<span style="position:relative;border-style:solid;border-width:10px 5px 0;border-color:#b71c1c transparent;top:17px;margin: 0 5px;"></span>&nbsp;arrows are created using CSS borders, which are created using the [`::before` pseduo-element](https://developer.mozilla.org/en-US/docs/Web/CSS/::before) for the element that has been assigned the `up` or `down` class:

```
.up::before {
    position: relative;
    content: "";
    top: -15px;
    border-style: solid;
    border-width: 0 5px 10px;
    border-color: #33691e transparent;
    margin-left: 5px;
}

.down::before {
    position: relative;
    content: "";
    top: 15px;
    border-style: solid;
    border-width: 10px 5px 0;
    border-color: #b71c1c transparent;
    margin-left: 5px;
}
```

### StockChart


## Handling Pane Navigation

When a row in a ViewBox is selected, the data for the row is stored in a variable in the UX Component Object (`{dialog.object}`.) A separate variable is created for each ViewBox to track the selected row in the gainers, losers, and custom ViewBox controls. 

When a panel navigate event occurs, the Stock Details is repopulated with the data for the selected row on the active panel. If no row is selected, the Stock Details are rendered empty by providing blank placeholder data (a JSON Object with a single property, `symbol`, which is empty.)

```
var activePanel = this.state.activePanel
var data = [{"symbol":""}];

if (activePanel == 'PANELCARD_2' && {dialog.object}.__gainers) {
    data = {dialog.object}.__gainers;
} else if (activePanel == 'PANELCARD_3' && {dialog.object}.__losers) {
    data = {dialog.object}.__losers;
} else if (activePanel == 'PANELCARD_4' && {dialog.object}.__custom) {
    data = {dialog.object}.__custom;
}

showTicker(data);
```