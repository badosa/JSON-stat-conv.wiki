> [Wiki](Home) ▸ **Examples**

Let's assume that you have to build a spreadsheet table of unemployment rate by country (columns) and year (rows).

![Sample spreadsheet](https://raw.githubusercontent.com/wiki/badosa/JSON-stat-conv/spreadsheet.png)

## Steps

### 1. Retrieve the unemployment rate by country in recent years from Eurostat

You'll need to find the Eurostat dataset id. Go to

http://ec.europa.eu/eurostat/data/database

and then

```
Tables on EU policy > Employment performance monitor - indicators (tesem) > Unemployment rate (**tesem120**)
```

Connect to the JSON-stat Eurostat API, and retrieve

http://ec.europa.eu/eurostat/wdds/rest/data/v2.1/json/en/tesem120?precision=1

You can view the contents of the dataset at

http://json-stat.com/explorer/#/http%3A%2F%2Fec.europa.eu%2Feurostat%2Fwdds%2Frest%2Fdata%2Fv2.1%2Fjson%2Fen%2Ftesem120%3Fprecision%3D1

To download the dataset from the comand line using Eurostat's API run [cURL](https://curl.haxx.se/dlwiz/?type=bin):

```
curl http://ec.europa.eu/eurostat/wdds/rest/data/v2.1/json/en/tesem120?precision=1 -o unr.jsonstat
```

JSON-stat keeps data and metadata completely apart because it is designed to be an efficient transport format. That probably makes it human-unfriendly. Fortunately, you can use jsonstat-conv to convert JSON-stat to other formats.

### 2. Convert JSON-stat to a more popular JSON data structure

If you don't have jsonstat-conv installed in your system or have a version that is lower than 0.5.3, please (re)install it:

```
npm install -g jsonstat-conv
```

To check your version of jsonstat-conv:

```
jsonstat2csv --version
```

jsonstat-conv includes a command to translate JSON-stat directly into CSV (**jsonstat2csv**). For example,

```
jsonstat2csv unr.jsonstat unr-comma.csv
```

will produce a comma-delimited CSV using dot as the decimal mark (_unr-comma.csv_).

If you need a semicolon-delimited CSV with comma as the decimal mark, use instead:

```
jsonstat2csv unr.jsonstat unr-semi.csv --column ";"
```

**jsonstat2csv** comes with several options that allow you to customize the output. For example, to include status information and rename the "Status" and "Value" columns to "symbol" and "rate":

```
jsonstat2csv unr.jsonstat unr-status.csv --status --vlabel rate --slabel symbol
```

**jsonstat2csv**, though, does not include options to change the structure of the data. These features are available only in **jsonstat2arrobj** which is the main way to export JSON-stat to other formats. In particular, *jsonstat2arrobj* converts JSON-stat JSON to an array of objects JSON (_arrobj_, from now on), which is probably the most popular structure used to exchange data in JSON. As a consequence, there are many tools out there to transform _arrobjs_ into other JSON flavors or even to convert them to CSVs.

So instead of converting Eurostat's JSON-stat directly to CSV using **jsonstat2csv** we are going to translate it to an _arrobj_ using **jsonstat2arrobj** and then convert it to CSV using open source tools.

_(To be continued)_
