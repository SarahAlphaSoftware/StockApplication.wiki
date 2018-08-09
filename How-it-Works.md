The Stock Application makes a REST call into the [iextrading API](https://iextrading.com/developer/docs/#getting-started) to retrieve a list of the top gainers, losers, and a user-defined list of stocks. Daily trade information is retrieved by making a request to the chart endpoint.

## Gainers, Losers

The Gainers and Losers panes show the top gainers and top losers from the last day of trading. The data is retrieved from the [list](https://iextrading.com/developer/docs/#list) endpoint and is used as the data source for the gainers and losers ViewBoxes.

### gainers ViewBox
 - Data source defined as a REST API.
 - Given the URL for the [gainers](https://api.iextrading.com/1.0/stock/market/list/gainers?displayPercent=true) endpoint:

`https://api.iextrading.com/1.0/stock/market/list/gainers?displayPercent=true`

 - ViewBox Layout built using the List Container then converted to HTML so that custom classes could be applied to individual fields.
  - A custom header is applied by post-processing the HTML (see the [Post-process Javascript](https://www.alphasoftware.com/documentation/index?search=ux%20viewbox%20builder%20post%20process%20js) property)

```
var header = getHeader();
return header + html
```

 - The _AARow item handles the click event to get the data from the selected ViewBox row and populate the Stock Details & Chart

```
{dialog.object}.__gainers = this.data[v];
showTicker({dialog.object}.__gainers);
```

### losers ViewBox
 - Data source defined as a REST API.
 - Given the URL for the [losers](https://api.iextrading.com/1.0/stock/market/list/losers?displayPercent=true) endpoint:

`https://api.iextrading.com/1.0/stock/market/list/losers?displayPercent=true`

 - ViewBox Layout built using the List Container then converted to HTML so that custom classes could be applied to individual fields.
  - A custom header is applied by post-processing the HTML (see the [Post-process Javascript](https://www.alphasoftware.com/documentation/index?search=ux%20viewbox%20builder%20post%20process%20js) property)

```
var header = getHeader();
return header + html
```

 - The _AARow item handles the click event to get the data from the selected ViewBox row and populate the Stock Details & Chart

```
{dialog.object}.__losers = this.data[v];
showTicker({dialog.object}.__losers);
```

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
 - ViewBox Layout built using the List Container then converted to HTML so that custom classes could be applied to individual fields.
 - A custom header is applied by post-processing the HTML (see the [Post-process Javascript](https://www.alphasoftware.com/documentation/index?search=ux%20viewbox%20builder%20post%20process%20js) property)

```
var header = getHeader();
return header + html
```

 - The _AARow item handles the click event to get the data from the selected ViewBox row and populate the Stock Details & Chart

```
{dialog.object}.__custom = this.data[v];
showTicker({dialog.object}.__custom);
```

## Stock Details

### Details ViewBox

The `Details` ViewBox is populated with the data from the selected row from either the `gainers`, `losers`, or `custom` ViewBox. The data source is configured as Static JSON. Sample data is provided to make it possible to design the layout for the control. The "symbol" property is set to an empty string before publishing the `Details` ViewBox. The ViewBox Layout includes a check to see if the "symbol" is blank. If it is blank, no HTML is generated for the layout.

The full template for the `Details` layout is shown below:

```
{*if symbol == ""}
    <!-- do not display vb - no symbol selected -->
{*else}
<div class="info{*if change > 0}Up{*elseif change < 0}Down{*endif}">
<div><span class="ticker">{symbol}</span><span class="exchange">{primaryExchange}<span></div>
<div><span class="company">{companyName}</span></div>
<div><span class="latestPrice">{latestPrice}</span><span class="change">{change}&nbsp;&nbsp;&nbsp;{changePercent}% <span class="{*if change > 0}up{*elseif change < 0}down{*endif}"></span></span></div>
<div class="infoRow">
    <div class="infoBox">
        <div class="label">open</div>
        <div class="number">{open}</div>
    </div>
    <div class="infoBox">
        <div class="label">prev close</div>
        <div class="number">{previousClose}</div>
    </div>
    <div class="infoBox">
        <div class="label">volume</div>
        <div class="number">{latestVolume:number('#,##0]')}</div>
    </div>
</div>
<div class="infoRow">
    <div class="infoBox">
        <div class="label">market cap</div>
        <div class="number">{marketCap:number('#,##0]')}</div>
    </div>
    <div class="infoBox">
        <div class="label">day range</div>
        <div class="number">{low:number('0.00>')} &mdash; {high:number('0.00>')}</div>
    </div>
    <div class="infoBox">
        <div class="label">52 week range</div>
        <div class="number">{week52Low:number('0.00>')} &mdash; {week52High:number('0.00>')}</div>
    </div>
</div>
</div>
{*endif}
```

The CSS for styling this template can be found on the CSS tab in the ViewBox Builder.

#### About the Arrows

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

The `StockChart` control is a server-side Chart control. The chart shown is a Stock chart. It shows the daily high, low, open, and close prices. The time period shown on the chart is a one-month span.

The `StockChart` data is derived from two data series. Both data series are Custom data series that are populated by calling two Xbasic functions.

#### The Ticker Data Series

The function to populate the Ticker data series simply returns the ticker symbol (read from the `TICKER` text box, if available.) The ticker symbol is used in the `StockChart` control's title. If no ticker symbol was passed to the Xbasic function, it returns an empty string.

```
function get_ticker as c (e as p)
    dim ticker as c = ""
    if eval_valid("e.dataSubmitted.TICKER") then
        ticker = e.dataSubmitted.TICKER
    end if
    get_ticker = ticker
end function
```

#### The StockPrice Data Series

The StockPrice data series is populated by making a call to the [batch](https://iextrading.com/developer/docs/#batch) endpoint using the ticker symbol provided (read from the `TICKER` text box, if available.) The data from the batch endpoint is transformed into the CR-LF delimited list format required by the data series. (See [json_to_crlf](https://www.alphasoftware.com/documentation/index?search=json_to_crlf%20function) to learn more about this function.) If no ticker symbol is provided, an empty string is returned by the function.

```
function get_series as c(e as p)

    dim ticker as c = ""
    dim data as c = ""

    if eval_valid("e.dataSubmitted.TICKER") then
        ticker = e.dataSubmitted.TICKER
    end if

    if (ticker <> "") then
        dim url as c = "https://api.iextrading.com/1.0/stock/market/batch?types=chart&range=1m&last=4&symbols="+ticker

        data = http_get_page2(url)

        ' Convert the JSON data to a CRLF delimited list of data
        data = json_to_crlf(json_path(data,"$..chart[*]"))

        ' Remove the first line of data. It contains the column names for the data
        data = *line_remove(data,1)
    end if

    get_series = data

end function
```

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

## Appendix

### `getHeader()` Function

The `getHeader()` function generates the HTML header that is added to the `gainers`, `losers`, and `custom` ViewBox controls. The class names in the generated HTML are defined in the ViewBoxes that call this function:

```
var getHeader = function () {
    var header = '<div class="listHeader"><div>';
    header += '<span class="vbItem">Symbol</span>';
    header += '<span class="vbItem">Value</span>';
    header += '<span class="vbItem">Change</span>';
    header += '<span class="vbItem">% Change</span>';
    header += '<span class="vbItem">1 Year</span>';
    header += '</div></div>';
    return header;
}
```