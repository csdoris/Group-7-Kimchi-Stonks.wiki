- [Authentication](#authentication)
- [User](#user)
- [Dashboard](#dashboard)

<a name="authentication"></a>
# Authentication

## Register
Register user in the database.\
Endpoint: `/auth/register`\
Method: `POST`

Request body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`  | user first name |
| lastName  | `string`  | user last name |
| email     | `string`  | user email |
| password  | `string`  | user password |

Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| user      | `object`  | user information |

``` json
{
  "user": {
    "firstName": "",
    "lastName": "",
    "email": "",
    "buyingPower": "",
    "totalEquity": "",
    "stocks": [],
    "accessToken": {
      "token": "",
      "expiresIn": ""
    }
  }
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`    | user first name |
| lastName  | `string`    | user last name |
| email     | `string`    | user email |
| buyingPower  | `number`    | user buying power |
| totalEquity  | `number`    | user total equity |
| stocks   | `Stock[]`    | user stocks |
| accessToken   | `object`    | user access token |


Status codes:\
`201 Created`: creation of user was successful
`400 Bad Request`: creation of user failed (if email is already in use)

_Example_:\
`POST /auth/register`

Request:

``` json
{
  "firstName": "John",
  "lastName": "Smith",
  "email": "john.smith@test.com",
  "password": "password"
}
```

Response:

`201 Created`

``` json
{
  "user": {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@test.com",
    "buyingPower": 0,
    "totalEquity": 0,
    "stocks": [],
    "accessToken": {
      "token": "xSc3%fd$2dsGF*96HazFn@DSa",
      "expiresIn": 3600
    }
  }
}
```

## Login
Authenticate user using the database.\
Endpoint: `/auth/login`\
Method: `POST`

Request body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| email     | `string`  | user email |
| password  | `string`  | user password |

Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| user      | `object`  | user information |

``` json
{
  "user": {
    "firstName": "",
    "lastName": "",
    "email": "",
    "buyingPower": "",
    "totalEquity": "",
    "stocks": [],
    "accessToken": {
      "token": "",
      "expiresIn": ""
    }
  }
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`    | user first name |
| lastName  | `string`    | user last name |
| email     | `string`    | user email |
| buyingPower  | `number`    | user buying power |
| totalEquity  | `number`    | user total equity |
| stocks   | `Stock[]`    | user stocks |
| accessToken   | `object`    | user access token |


Status codes:\
`200 OK`: authentication of user was successful
`400 Bad Request`: authentication of user failed (if email or password is incorrect)

_Example_:\
`POST /auth/login`

Request:

``` json
{
  "email": "john.smith@test.com",
  "password": "password"
}
```

Response:

`200 OK`

``` json
{
  "user": {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@test.com",
    "buyingPower": 0,
    "totalEquity": 0,
    "stocks": [],
    "accessToken": {
      "token": "fhsD34FD&%234h*45fd&DShsa",
      "expiresIn": 3600
    }
  }
}
```

## Auto Login
Authenticate user automatically using user token.\
Endpoint: `/auth/auto-login`\
Method: `GET`

Request header:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| Authorization | `string`  | user token |

Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| user      | `object`  | user information |

``` json
{
  "user": {
    "firstName": "",
    "lastName": "",
    "email": "",
    "buyingPower": "",
    "totalEquity": "",
    "stocks": [],
    "accessToken": {
      "token": "",
      "expiresIn": ""
    }
  }
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`    | user first name |
| lastName  | `string`    | user last name |
| email     | `string`    | user email |
| buyingPower  | `number`    | user buying power |
| totalEquity  | `number`    | user total equity |
| stocks   | `Stock[]`    | user stocks |
| accessToken   | `object`    | user access token |


Status codes:\
`200 OK`: auto authentication of user was successful
`400 Bad Request`: auto authentication of user failed (if token is incorrect)

_Example_:\
`GET /auth/auto-login`

Request header:

``` json
{
  "Authorization": "Bearer fhsD34FD&%234h*45fd&DShsa"
}
```

Response:

`200 OK`

``` json
{
  "user": {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@test.com",
    "buyingPower": 0,
    "totalEquity": 0,
    "stocks": [],
    "accessToken": {
      "token": "fhsD34FD&%234h*45fd&DShsa",
      "expiresIn": 3600
    }
  }
}
```

<a name="user"></a>
# User

## Get User Information
Get the information of the user that is currently signed in.\
Endpoint: `/user/info`\
Method: `GET`

Request header:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| Authorization | `string`  | user token |

Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| user      | `object`  | user information |

``` json
{
  "user": {
    "firstName": "",
    "lastName": "",
    "email": "",
    "buyingPower": "",
    "totalEquity": "",
    "stocks": [],
    "accessToken": {
      "token": "",
      "expiresIn": ""
    }
  }
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`    | user first name |
| lastName  | `string`    | user last name |
| email     | `string`    | user email |
| buyingPower  | `number`    | user buying power |
| totalEquity  | `number`    | user total equity |
| stocks   | `Stock[]`    | user stocks |
| accessToken   | `object`    | user access token |


Status codes:\
`200 OK`: getting user information was successful
`400 Bad Request`: could not find user with specific id.

_Example_:\
`GET /user/info`

Request header:

``` json
{
  "Authorization": "Bearer fhsD34FD&%234h*45fd&DShsa"
}
```

Response:

`200 OK`

``` json
{
  "user": {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@test.com",
    "buyingPower": 0,
    "totalEquity": 0,
    "stocks": [],
    "accessToken": {
      "token": "fhsD34FD&%234h*45fd&DShsa",
      "expiresIn": 3600
    }
  }
}
```

## Buy Stock
Buy a certain stock under a user's account.\
Endpoint: `/user/buy`\
Method: `POST`

Request header:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| Authorization | `string`  | user token |

Request body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| symbol    | `string`  | The symbol of the stock bought |
| shares    | `Number`  | The number of shares bought |
| stockPrice | `Number`  | The market price per share of stock |
| totalSpent | `Number`  | The total money spent in this transaction |


Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| user      | `object`  | user information |

``` json
{
  "user": {
    "firstName": "",
    "lastName": "",
    "email": "",
    "buyingPower": "",
    "totalEquity": "",
    "stocks": [{
            "shares": "",
            "totalChange": "", 
            "symbol": "",
            "averagePrice": "",
            "owner": ""
     }],
    "accessToken": {
      "token": "",
      "expiresIn": ""
    }
  }
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`    | user first name |
| lastName  | `string`    | user last name |
| email     | `string`    | user email |
| buyingPower  | `number`    | user buying power |
| totalEquity  | `number`    | user total equity |
| stocks   | `Stock[]`    | user stocks |
| shares   | `number`    | number of shares user owns regarding that stock |
| totalChange   | `string`    | the total price change and percentage gain/loss of the stock |
| symbol    | `string`  | The symbol of the stock bought |
| averagePrice    | `number`  | The average price of the user's stock purchase per share |
| owner    | `string`  | the id of the owner of the shares. |
| accessToken   | `object`    | user access token |


Status codes:\
`200 OK`: purchase was successful
`400 Bad Request`: User could not be found.
`400 Bad Request`: Could not finish the purchase.
`400 Bad Request`: Purchase exceeds buying power.

_Example_:\
`GET /user/buy`

Request header:

``` json
{
  "Authorization": "Bearer fhsD34FD&%234h*45fd&DShsa"
}
```

Response:

`200 OK`

``` json
{
  "user": {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@test.com",
    "buyingPower": 0,
    "totalEquity": 10.00,
    "stocks": [{
            "shares": 1,
            "totalChange": "+0.00 (+0.00%)",
            "symbol": "SRL",
            "averagePrice": 10.00,
            "owner": "6090dfa2cc548d09d8e54ae1"
     }],
    "accessToken": {
      "token": "fhsD34FD&%234h*45fd&DShsa",
      "expiresIn": 3600
    }
  }
}
```
## Sell Stock
Sell a certain stock under a user's account.\
Endpoint: `/user/sell`\
Method: `POST`

Request header:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| Authorization | `string`  | user token |

Request body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| symbol    | `string`  | The symbol of the stock being sold |
| sellingAmount    | `Number`  | The number of shares being sold |
| stockPrice | `Number`  | The market price per share of stock |


Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| user      | `object`  | user information |

``` json
{
  "user": {
    "firstName": "",
    "lastName": "",
    "email": "",
    "buyingPower": "",
    "totalEquity": "",
    "stocks": [{
            "shares": "",
            "totalChange": "", 
            "symbol": "",
            "averagePrice": "",
            "owner": ""
     }],
    "accessToken": {
      "token": "",
      "expiresIn": ""
    }
  }
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`    | user first name |
| lastName  | `string`    | user last name |
| email     | `string`    | user email |
| buyingPower  | `number`    | user buying power |
| totalEquity  | `number`    | user total equity |
| stocks   | `Stock[]`    | user stocks |
| shares   | `number`    | number of shares user owns regarding that stock |
| totalChange   | `string`    | the total price change and percentage gain/loss of the stock |
| symbol    | `string`  | The symbol of the stock bought |
| averagePrice    | `number`  | The average price of the user's stock purchase per share |
| owner    | `string`  | the id of the owner of the shares. |
| accessToken   | `object`    | user access token |


Status codes:\
`200 OK`: purchase was successful
`400 Bad Request`: User could not be found.
`400 Bad Request`: could not find stock.
`400 Bad Request`: cannot sell more units than currently purchased.

_Example_:\
`GET /user/sell`

Request header:

``` json
{
  "Authorization": "Bearer fhsD34FD&%234h*45fd&DShsa"
}
```

Response:

`200 OK`

``` json
{
  "user": {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@test.com",
    "buyingPower": 100.00,
    "totalEquity": 0,
    "stocks": [],
    "accessToken": {
      "token": "fhsD34FD&%234h*45fd&DShsa",
      "expiresIn": 3600
    }
  }
}
```
## Add Buying Power
Add onto user's current buying power.\
Endpoint: `/user/add`\
Method: `POST`

Request header:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| Authorization | `string`  | user token |

Request body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| amount    | `number`  | The amount of buying power added |



Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| user      | `object`  | user information |

``` json
{
  "user": {
    "firstName": "",
    "lastName": "",
    "email": "",
    "buyingPower": "",
    "totalEquity": "",
    "stocks": [{
            "shares": "",
            "totalChange": "", 
            "symbol": "",
            "averagePrice": "",
            "owner": ""
     }],
    "accessToken": {
      "token": "",
      "expiresIn": ""
    }
  }
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| firstName | `string`    | user first name |
| lastName  | `string`    | user last name |
| email     | `string`    | user email |
| buyingPower  | `number`    | user buying power |
| totalEquity  | `number`    | user total equity |
| stocks   | `Stock[]`    | user stocks |
| accessToken   | `object`    | user access token |


Status codes:\
`200 OK`: purchase was successful
`400 Bad Request`: User could not be found.
`400 Bad Request`: cannot add negative value.

_Example_:\
`GET /user/add`

Request header:

``` json
{
  "Authorization": "Bearer fhsD34FD&%234h*45fd&DShsa"
}
```

Response:

`200 OK`

``` json
{
  "user": {
    "firstName": "John",
    "lastName": "Smith",
    "email": "john.smith@test.com",
    "buyingPower": 100.00,
    "totalEquity": 0,
    "stocks": [],
    "accessToken": {
      "token": "fhsD34FD&%234h*45fd&DShsa",
      "expiresIn": 3600
    }
  }
}
```

<a name="dashboard"></a>
# Dashboard

## Search
Search for stocks that match a keyword.\
Endpoint: `/dashboard/search`\
Method: `GET`

Query parameters:\
`keyword`: search keyword

Response body:
| Property  | Type      | Description |
| ----------| --------- | ----------- |
| matches   | `match[]` | array of matches |

``` json
match: {
  "symbol": "",
  "name": ""
}
```

| Property  | Type      | Description |
| ----------| --------- | ----------- |
| symbol    | string    | matching stock symbol |
| name      | string    | matching stock name |

Status codes:\
`200 OK`: all matches (if any) found and returned

_Example_:\
`GET /dashboard/search?keyword=AAP`

Response:

`200 OK`

``` json
{
  "matches": [
    {
      "symbol": "AAP",
      "name": "Advance Auto Parts, Inc."
    },
    {
      "symbol": "AAPL",
      "name": "Apple Inc."
    }
  ]
}
```

## Trending Stocks
Get a list of the top 30 trending stocks (highest gains).\
Endpoint: `/dashboard/trending-stocks`\
Method: `GET`

Response body:
| Property          | Type         | Description |
| ----------------- | ------------ | ----------- |
| mostGainerStock   | `trending[]` | array of trending stocks |

``` json
trending: {
  "ticker": "",
  "changes": 0,
  "price": "",
  "changesPercentage": "",
  "companyName": ""
}
```

| Property          | Type         | Description |
| ----------------- | ------------ | ----------- |
| ticker            | string       | stock symbol |
| changes           | number       | stock price change |
| price             | string       | current stock price |
| changesPercentage | string       | stock percentage change |
| companyName       | string       | stock name |

Status codes:\
`200 OK`: trending stocks returned

_Example_:\
`GET /dashboard/trending-stocks`

Response:

`200 OK`

``` json
{
  "mostGainerStock": [
    {
      "ticker": "ISNS",
      "changes": 1.93,
      "price": "6.52",
      "changesPercentage": "(+42.05%)",
      "companyName": "Image Sensing Systems Inc"
    },
    {
      "ticker": "MOTS",
      "changes": 0.3,
      "price": "1.39",
      "changesPercentage": "(+27.52%)",
      "companyName": "Motus GI Holdings Inc"
    },
    ...
    {
      "ticker": "ARQT",
      "changes": 2.95,
      "price": "33.5",
      "changesPercentage": "(+9.66%)",
      "companyName": "Arcutis Biotherapeutics Inc"
    }
  ]
}
```

## Stock Overview
Get the stock overview information for a given stock symbol.\
Endpoint: `/dashboard/stock-overview/:symbol`\
Method: `GET`

Response body:
| Property     | Type   | Description |
| ------------ | ------ | ----------- |
| symbol       | string | stock symbol |
| name         | string | stock company name |
| currentPrice | string | current stock price |
| yearLow      | string | 52 week low stock price |
| yearHigh     | string | 52 week high stock price |
| volume       | string | today's stock trading volume |
| marketCap    | string | stock market capitalisation |

Status codes:\
`200 OK`: stock overview data retrieved for the given symbol\
`404 Not Found`: stock symbol not found

_Example_:\
`GET /dashboard/stock-overview/AAPL`

Response:

`200 OK`

``` json
{
  "symbol": "AAPL",
  "name": "Apple Inc.",
  "currentPrice": "131.46",
  "yearLow": "71.4625",
  "yearHigh": "145.09",
  "volume": "109,839,466",
  "marketCap": "2.21 T"
}
```

## Predict Price
Calculate a (default: 1-year) price prediction for the given stock symbol.\
Endpoint: `/dashboard/predict-price/:symbol`\
Method: `GET`

Query parameters:\
`days`: calculate price prediction for x days from today (default is 1 year)

Response body:
| Property   | Type   | Description |
| ---------- | ------ | ----------- |
| prediction | number | price prediction |

Status codes:\
`200 OK`: price prediction calculated for the given symbol\
`404 Not Found`: stock symbol not found

_Example_:\
`GET /dashboard/predict-price/AAPL?days=31`

Response:

`200 OK`

``` json
{
  "prediction": 131.24
}
```

## Time Series: Response Format
This response format applies for the next four endpoints.

Response body:
| Property       | Type       | Description |
| -------------- | ---------- | ----------- |
| metaData       | `metadata` | stock metadata |
| timeSeriesData | `data[]`   | time series data |

``` json
metadata: {
  "symbol": "",
  "interval": ""
}
```

| Property   | Type       | Description |
| ---------- | ---------- | ----------- |
| symbol     | string     | stock symbol |
| interval   | string     | time series interval |

``` json
data: {
  "xAxis": "",
  "open": 0,
  "high": 0,
  "low": 0,
  "close": 0,
  "volume": 0
}
```

| Property  | Type   | Description |
| --------- | ------ | ----------- |
| xAxis     | string | x axis label for this data point |
| open      | number | stock opening price for interval |
| high      | number | stock high price for interval |
| low       | number | stock low price for interval |
| close     | number | stock closing price for interval |
| volume    | number | stock trading volume for interval |


## Time Series: Intraday
Retrieve the intraday (30min interval) price data for the given stock symbol.\
Endpoint: `/dashboard/time-series/intraday/:symbol`\
Method: `GET`

Response body:\
See [Time Series: Response Format](/csdoris/Group-7-Kimchi-Stonks/wiki/API-Endpoints#time-series-response-format)\
`metadata.interval`: `30min`\
`data.xAxis`: values `09:30`, `10:00`, ..., `15:30`

Status codes:\
`200 OK`: intraday price data retrieved for the given symbol\
`404 Not Found`: stock symbol not found

_Example_:\
`GET /dashboard/time-series/intraday/AAPL`

Response:

`200 OK`

``` json
{
  "metaData": {
    "symbol": "AAPL",
    "interval": "30min"
  },
  "timeSeriesData": [
    {
      "xAxis": "09:30",
      "open": 132.11,
      "high": 132.84,
      "low": 131.93,
      "close": 132.76,
      "volume": 14653657
    },
    {
      "xAxis": "10:00",
      "open": 132.75,
      "high": 133.29,
      "low": 132.2,
      "close": 133.29,
      "volume": 19086132
    },
    ...
    {
      "xAxis": "15:30",
      "open": 131.68,
      "high": 131.72,
      "low": 131.07,
      "close": 131.52,
      "volume": 12227806
    }
  ]
}
```

## Time Series: Daily
Retrieve the daily price data for the given stock symbol for the last 5 trading days.\
Endpoint: `/dashboard/time-series/daily/:symbol`\
Method: `GET`

Response body:\
See [Time Series: Response Format](/csdoris/Group-7-Kimchi-Stonks/wiki/API-Endpoints#time-series-response-format)\
`metadata.interval`: `Daily`\
`data.xAxis`: values `Mon`, `Tue`, `Wed`, `Thu`, `Fri`

Status codes:\
`200 OK`: daily price data retrieved for the given symbol\
`404 Not Found`: stock symbol not found

_Example_:\
`GET /dashboard/time-series/daily/AAPL`

Response:

`200 OK`

``` json
{
  "metaData": {
    "symbol": "AAPL",
    "interval": "Daily"
  },
  "timeSeriesData": [
    {
      "xAxis": "Mon",
      "open": 134.83,
      "high": 135.06,
      "low": 133.56,
      "close": 134.72,
      "volume": 66905100
    },
    {
      "xAxis": "Tue",
      "open": 135.01,
      "high": 135.41,
      "low": 134.11,
      "close": 134.39,
      "volume": 66015800
    },
    {
      "xAxis": "Wed",
      "open": 134.31,
      "high": 135.02,
      "low": 133.08,
      "close": 133.58,
      "volume": 107760100
    },
    {
      "xAxis": "Thu",
      "open": 136.47,
      "high": 137.07,
      "low": 132.45,
      "close": 133.48,
      "volume": 151101000
    },
    {
      "xAxis": "Fri",
      "open": 131.78,
      "high": 133.56,
      "low": 131.07,
      "close": 131.46,
      "volume": 109713200
    }
  ]
}
```

## Time Series: Monthly
Retrieve the monthly price data for the given stock symbol for the last 12 months.\
Endpoint: `/dashboard/time-series/monthly/:symbol`\
Method: `GET`

Response body:\
See [Time Series: Response Format](/csdoris/Group-7-Kimchi-Stonks/wiki/API-Endpoints#time-series-response-format)\
`metadata.interval`: `Monthly`\
`data.xAxis`: values `Jan`, `Feb`, ..., `Dec`

Status codes:\
`200 OK`: monthly price data retrieved for the given symbol\
`404 Not Found`: stock symbol not found

_Example_:\
`GET /dashboard/time-series/monthly/AAPL`

Response:

`200 OK`

``` json
{
  "metaData": {
    "symbol": "AAPL",
    "interval": "Monthly"
  },
  "timeSeriesData": [
    {
      "xAxis": "May",
      "open": 71.56,
      "high": 81.06,
      "low": 71.46,
      "close": 79.49,
      "volume": 2806405200
    },
    {
      "xAxis": "Jun",
      "open": 79.44,
      "high": 93.1,
      "low": 79.3,
      "close": 91.2,
      "volume": 3243375600
    },
    ...
    {
      "xAxis": "Apr",
      "open": 123.66,
      "high": 137.07,
      "low": 122.49,
      "close": 131.46,
      "volume": 1889322700
    }
  ]
}
```

## Time Series: Yearly
Retrieve the yearly price data for the given stock symbol for up to the last 10 years.\
Endpoint: `/dashboard/time-series/yearly/:symbol`\
Method: `GET`

Response body:\
See [Time Series: Response Format](/csdoris/Group-7-Kimchi-Stonks/wiki/API-Endpoints#time-series-response-format)\
`metadata.interval`: `Yearly`\
`data.xAxis`: values `2020`, `2021`, etc.

Status codes:\
`200 OK`: yearly price data retrieved for the given symbol\
`404 Not Found`: stock symbol not found

_Example_:\
`GET /dashboard/time-series/yearly/AAPL`

Response:

`200 OK`

``` json
{
  "metaData": {
    "symbol": "AAPL",
    "interval": "Yearly"
  },
  "timeSeriesData": [
    {
      "xAxis": "2011",
      "open": 12.49,
      "high": 14.45,
      "low": 11.09,
      "close": 13.95,
      "volume": 26829857600
    },
    {
      "xAxis": "2012",
      "open": 20.89,
      "high": 22.14,
      "low": 18.65,
      "close": 21.81,
      "volume": 27871821600
    },
    ...
    {
      "xAxis": "2021",
      "open": 131.78,
      "high": 133.56,
      "low": 131.07,
      "close": 131.46,
      "volume": 109839466
    }
  ]
}
```