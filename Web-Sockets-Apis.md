# Web Sockets
**Pay Load**

**Request**:
```
MethodName: subscribeRoom
Parameter: {"pair":"BTC/USD"}
```

**Response:**
```javascript
  [ 
   "statRecordsByPair",
   { 
      "sellOrdersSummary":[ 

      ],
      "buyOrdersSummary":[ 
         [ 
            "7432.09103",
            0.19712974
         ],
         [ 
            "7432.2056",
            0.22572029
         ]
      ],
      "tradeHistory":[ 
         [ 
            "2019-12-09T08:48:54.531Z",
            7434.57292,
            0.07872026
         ],
         [ 
            "2019-12-09T08:48:53.532Z",
            7433.60179,
            0.1441588
         ]
      ],
      "navBarStats":{ 
         "Last":7434.57292,
         "High":7780.9872,
         "Low":7423.00708,
         "Volume":179.23316401,
         "TotalTradeVolume":27279.11444372
      },
      "tradePair":{ 
         "pair":"BTC/USD",
         "sellRate":7681.968,
         "buyRate":7781.968,
         "fee":0.25,
         "maximum":100000,
         "minimum":0.002
      },
      "depthChartData":{ 
         "sellOrders":[ 
            [ 
               8115.7,
               591.32
            ],
            [ 
               8116.4,
               591.32
            ]
         ],
         "buyOrders":[ 
            [ 
               8210.1,
               9.56
            ],
            [ 
               8211.5,
               9.57
            ],
            [ 
               8213.3,
               17.18
            ]            [ 
               8310,
               857.42
            ]
         ]
      },
      "pair":"BTC/USD"
   }
]
```
**When new Order Place in system**:
**Response:**
```
 "statRecordsByPair",
   { 
      "sellOrdersSummary":[ 

      ],
      "buyOrdersSummary":[ 
         [ 
            "7432.09103",
            0.19712974
         ],
         [ 
            "7432.2056",
            0.22572029
         ]
      ], "pair":"BTC/USD"
  }
```


