## Real-Time Simulation  ##
One of the biggest advantages of using this software is the possibility to simulate forecasts in a way that the calendar of data releases is taken into account. Forecasting simulations are important because they help to understand how accurate the model is before using it in practice. 

###Modeling the real-time dataflow###
The illustrations of this page have been taken from the paper by [Basselier, De-Antonio-Liedo and Langenus (2016)](https://www.dropbox.com/s/bpzovfcuvf84ixn/EASurveys.pdf?dl=0), who use a dynamic factor model to construct a ranking of the most useful data releases. Such ranking depends not only on their quality but also on their timeliness.  In their context, there are more than 30 variables each one published at a different point in time, which can be represented in a very stylized way for the purposes of this Wiki. The y-axis represents either the point in time in which the indicators are released (red triangles) or the period of time to which the indicator refers (blue bars).  

![dataflow](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/RealtimeDataflow.gif)


However, the information coming from a detailed calendar is essential to build realistic forecasting simulations. Fortunately, we show below that such information can be introduced in *J*Demetra+Nowcasting in a straightforward manner without the need to use simplifications: one just needs to specify in the  `MODEL` tab the publication lag for each indicator in terms of days. Surveys, which are often released before the month has ended, will require the specification of a negative publication lag. As it is clear from the picture below, the `MODEL` tab that we use to parameterize the factor model is also used here to model the real-time dataflow:


![setup](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/SimulationSetup.png)

In this case, the forecasts will be stored for all variables and they will be updated every time there is a new release.

### Simulation set-up###
Once we have modeled the real-time dataflow, we need to decide for how many years we want to run the model. Also, as shown below, we will specify dates in which the dynamic factor model will be re-estimated. The estimation options are the same ones that have been used initially. In this example, the re-estimation takes place on the first day of each year, even if the forecasts are updated every time there is a new release:

![setup2](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/SimulationSpecify.gif)

**Remarks**:

- Running the simulation can take a long time if the estimation options require a very large number of iterations or the convergence criteria are very strict. 
- Before starting to run the forecasting simulations, the program will ask you to specify a folder where the forecasts will be stored. However, it is not necessary to look at it, since all results are also accessible through the `OUTPUT` tab.

### Visual Evaluation ###
Let's look at the forecasts for German GDP in the `OUTPUT` tab. As you can see in the video below, you need to select the sample you want to visualize and select the different points in time (i.e. forecasting horizons) in which the forecasts are computed. For example, **fh(44)** represents the forecast obtained 44 days **after** the quarter has ended, while **fh(-30)** is obtained 30 days **before** the end of the quarter. The yellow bars represent the Flash GDP growth for Germany, which is the target we want to anticipate:

![fixedhorizon](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/SimulationOutputFixedH.gif)

We can look at the forecasts from a different perspective. The following video shows how the program represents the continuous evolution of the nowcasts for all  quarters selected. The nowcasts from the multivariate dynamic factor model (in blue) can be compared with the naïve forecasts coming from an ARIMA model (in green color), while the actual GDP growth rates is represented by a red line. The graphical interface also allows users to focus on a particular quarter by double clicking on it:

![rtview](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/SimulationOutputRT.gif)


### Forecasting Accuracy Tests ###

TO BE COMPLETED
 
- Standard asymptotics: Diebold & Mariano (1995), Diebold (2013)
- Fixed-Smoothing asymptotics (for small samples): Coroneo and Iaccone (2016)

### Nowcasting uncertainty###

Rather than looking at the forecasts for each period of time, we can focus on the average performance  of the model over a given sample in function of how close we are to the publication date of the target variable.  The graph below represents the squared root mean squared error (RMSE) in the y-axis in function of the number of days before (-) or after (+) the end of the quarter (i.e. the forecasting horizon). 

The blue line corresponds once again to the dynamic factor model, while the red line represents the RMSE of an ARIMA benchmark. The yellow line corresponds to the RMSE that would be expected from the model in the absence of misspecification  if instead of having  finite sample to evaluate the model we would have a large number of observations. In other words, the yellow line represents the theoretical uncertainty that users of the model can expect:
 
![rmseview](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/SimulationOutputRMSE.gif)
