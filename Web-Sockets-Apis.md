# Web Sockets
**Pay Load**

Request:
```
MethodName: statRecordsByPair
```

**Response:**
```javascript
        {
          "sellOrdersSummary":[],   
          "buyOrdersSummary":[["7381.22267",0.00939051],["7381.07921",0.09422499]],
          "tradeHistory":[["2019-12-05T15:18:35.358Z",7381.19523,0.01060168]]
        }
```
**24 Hours trade stats**

Request:
```
MethodName: navBarStats
```

**Response:**
```javascript
"navBarStats": {
                 "Last":7381.19523,
                 "High":7384.97986,
                 "Low":7280.01358,
                 "Volume":295.5889475,
                 "TotalTradeVolume":27032.44653823
               }
```
**depthChartData**

Request:
```
MethodName: statRecordsByPair
```

**Response:**
```javascript
 "depthChartData":{ 
                    "sellOrders":[
                      [8115.7,591.32],
                      [8116.4,591.32],
                      [8116.7,568.11]],
                    "buyOrders":[
                      [8210.1,9.56],
                      [8211.5,9.57],
                      [8213.3,17.18],]
                  },"pair":"BTC/USD"}]
```

