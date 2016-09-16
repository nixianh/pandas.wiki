'''

# necessary imports for the workbook
import pandas as pd
import pandas.io.data
import numpy as np
import datetime
import matplotlib.pyplot as plt

def getStockDatal(ticker, start, end):
    # read the data
    data = pd.io.data.DataReader(ticker, "yahoo", start, end)
    # rename this column
    data.rename(columns={'Adj Close': 'AdjClose'}, inplace=True)
    # insert in the ticker as a column
    data.insert(0, "Ticker", ticker)
    return data

# gets data for multiple stocks
# tickers: a list of stock symbols to fetch
# start and end are the start end end dates
def getDataForMultipleStocks(tickers, start, end):
    # we return a dictionary
    stocks = dict()
    # loop through all the tickers
    for ticker in tickers:
        # get the data for the specific ticker
        s = getStockDatal(ticker, start, end)
        # add it to the dictionary
        stocks[ticker] = s
    # return the dictionary
    return stocks

# given the dictionary of data frames,
# pivots a given column into values with column
# names being the stock symbols
def pivotTickersToColumns(raw, column):
    items = []
    # loop through all dictionary keys
    for key in raw:
        # get the data for the key
        data = raw[key]
        # extract just the column specified
        subset = data[["Ticker", column]]
        # add to items
        items.append(subset)

    # concatenate all the items
    combined = pd.concat(items)
    # reset the index
    ri = combined.reset_index()
    # return the pivot
    return ri.pivot("Date", "Ticker", column)
def data_get():

    # get the data for all the stocks that we want
    start = datetime.datetime(2012, 1, 1)
    end = datetime.datetime(2014, 12, 31)
    raw = getDataForMultipleStocks(
        ["MSFT", "AAPL", "GE", "IBM", "AA", "DAL",
         "UAL", "PEP", "KO"],
        start, end)
    return raw

import sqlite3
def store_data(raw):
    # create connection
    connection = sqlite3.connect("mystocks.sqlite")
    # .to_sql() will create SQL to store the DataFrame
    # in the specified table.  if_exists specifies
    # what to do if the table already exists
    #raw.to_sql("STOCK_DATA", connection, if_exists="append")
    raw.to_sql("STOCK_DATA", connection, if_exists="replace")

    # commit the SQL and close the connection
    connection.commit()
    connection.close()

def get_data():
    # create connection
    connection = sqlite3.connect("mystocks.sqlite")
    stocks = pd.io.sql.read_sql("SELECT * FROM STOCK_DATA;",
                                 connection, index_col='Date')

    connection.close()
    return stocks

def get_data_1(sql_cmd):
    # create connection
    connection = sqlite3.connect("mystocks.sqlite")
    stocks = pd.io.sql.read_sql(sql_cmd,
                                 connection, index_col='Date')

    connection.close()
    return stocks

def test1():
    raw = data_get()
    # do the pivot
    close_px = pivotTickersToColumns(raw, "AdjClose")
    # peek at the result
    print close_px[:5]

def test2():
    start = datetime.datetime(2012, 1, 9)
    end = datetime.datetime(2014, 1, 10)
    # raw = getStockDatal("MSFT", start, end)
    # store_data(raw)
    # raw = getStockDatal("IBM", start, end)
    # store_data(raw)
    raw = getStockDatal("PEP", start, end)
    store_data(raw)
    # stokes=get_data_1("SELECT * FROM STOCK_DATA WHERE Ticker='IBM';")
    # stokes=get_data_1("SELECT * FROM STOCK_DATA WHERE Ticker='PEP';")
    stokes=get_data_1("SELECT * FROM STOCK_DATA;")
    #print stokes.head(20)
    #print stokes.drop_duplicates()
    return stokes

def calc_kdj():
    start = datetime.datetime(2012, 1, 9)
    end = datetime.datetime(2012, 3, 10)
    stock_data = getStockDatal("PEP", start, end)

    low_list = pd.rolling_min(stock_data['Low'], 9)
    low_list.fillna(value=pd.expanding_min(stock_data['Low']), inplace=True)
    high_list = pd.rolling_max(stock_data['High'], 9)
    high_list.fillna(value=pd.expanding_max(stock_data['High']), inplace=True)
    rsv = (stock_data['Close'] - low_list) / (high_list - low_list) * 100
    stock_data['KDJ_K'] = pd.ewma(rsv, com=2)
    stock_data['KDJ_D'] = pd.ewma(stock_data['KDJ_K'], com=2)
    stock_data['KDJ_J'] = 3 * stock_data['KDJ_K'] - 2 * stock_data['KDJ_D']
    stock_data['KDJ_mark'] = ''
    kdj_position = stock_data['KDJ_K'] > stock_data['KDJ_D']
    stock_data.loc[kdj_position[(kdj_position == True) & (kdj_position.shift() == False)].index, 'KDJ_mark'] = 'Gold'
    stock_data.loc[kdj_position[(kdj_position == False) & (kdj_position.shift() == True)].index, 'KDJ_mark'] = 'DEAD'
    print stock_data['KDJ_mark']
    stock_data[['KDJ_K', 'KDJ_D', 'KDJ_J']].plot()
    plt.savefig('5104OS_07_21.png', bbox_inches='tight', dpi=300)

def calc_kdj_return():
    start = datetime.datetime(2012, 1, 9)
    end = datetime.datetime(2014, 3, 10)
    stock_data = getStockDatal("IBM", start, end)
    store_data(stock_data)
    stock_data=get_data()
    low_list = pd.rolling_min(stock_data['Low'], 9)
    low_list.fillna(value=pd.expanding_min(stock_data['Low']), inplace=True)
    high_list = pd.rolling_max(stock_data['High'], 9)
    high_list.fillna(value=pd.expanding_max(stock_data['High']), inplace=True)
    rsv = (stock_data['Close'] - low_list) / (high_list - low_list) * 100
    stock_data['KDJ_K'] = pd.ewma(rsv, com=2)
    stock_data['KDJ_D'] = pd.ewma(stock_data['KDJ_K'], com=2)
    stock_data['KDJ_J'] = 3 * stock_data['KDJ_K'] - 2 * stock_data['KDJ_D']
    #stock_data['KDJ_mark'] = ''
    kdj_position = stock_data['KDJ_K'] > stock_data['KDJ_D']
    stock_data.loc[kdj_position[(kdj_position == True) & (kdj_position.shift() == False)].index, 'KDJ_mark'] = 1
    stock_data.loc[kdj_position[(kdj_position == False) & (kdj_position.shift() == True)].index, 'KDJ_mark'] = 0
    stock1 = stock_data['KDJ_mark'].fillna(method='ffill').fillna(0)
    stock_data['order'] = stock1
    stock_data['PctChg'] = stock_data.Close.pct_change().shift(-1)
    stock_data['cumDefault'] = (1 + stock_data.PctChg).cumprod() - 1
    stock_data['ret'] = stock_data.PctChg * stock_data.order
    stock_data['cumret0'] = (1 + stock_data.ret).cumprod() - 1

    print stock1

    ax1	=	plt.subplot2grid((3,1),	(0,0))
    ax2	=	plt.subplot2grid((3,1),	(1,0))
    ax3	=	plt.subplot2grid((3,1),	(2,0))
    #stock_data[['KDJ_K', 'KDJ_D', 'KDJ_J']].plot()
    stock_data[['cumret0']].plot(ax=ax1)
    stock_data[['KDJ_K', 'KDJ_D', 'KDJ_J']].plot(ax=ax2)
    stock_data[['cumDefault']].plot(ax=ax3)
    plt.savefig('5104OS_07_22.png', bbox_inches='tight', dpi=300)

calc_kdj_return()




