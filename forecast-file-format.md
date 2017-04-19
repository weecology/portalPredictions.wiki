Forecasts will be held in csv files in a common format. Any model must produce forecasts in this format, and any comparison script should expect to see them in this format. Forecasts can be in their own files, the filename of which can be anything.   
Columns of the csv file are as follows:  

`date`: the date the model was run on. In the format `'YYYY-MM-DD'`. If hindcasting is done then the date will be a later date than `forecastyear` or `forecastmonth`   
`forecastmonth`: the month of a prediction  (will be depreciated in the future)  
`forecastyear`: the year of a prediction   (will be depreciated in the future)  
`NewMoonNumber`: the new moon ID of the prediction (new moon 1 is the first sample in 1977)  
`model`: the name of the model  
`currency`: the type  of value being predicted. Valid values are:   `c('abundance','richness','biomass','energy')`

`level`: the spatial level of the site being predicted. Valid values are:   `c('All','Controls','FullExclosure','KratExclosure','Plot1','Plot2',...,'Plot24')`  

`species`: the species being predicted. Value are all the rodent species codes (`c('DM','DL','OM'..etc)`) or `'total'` for the combined prediction of all species. 

`estimate`: the  mean value of the prediction  
`lowerPI`: the lower bound of the predicted 90% CI  
`upperPI`: the upper bound of the predicted 90% CI    

Note that `currency`, `level`, and `species` are the 3 unique things which models will be compared with. ie. a model predicting level: all, currency: abundance, species: all will only be compared against models making those same predictions.