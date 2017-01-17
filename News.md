## Reading News  ##

Here we show how to interpret revisions in the forecasts in terms of surprises in new data releases. The illustrations of this page have been constructed using with the model developed by [Basselier, De-Antonio-Liedo and Langenus (2016)](https://www.dropbox.com/s/bpzovfcuvf84ixn/EASurveys.pdf?dl=0). Download the paper for an explanation of the methodology and the relevant references. 



###The concept ###
This figure represents two consecutive information sets and the weights associated to the news.  Note that the weight's subindex corresponds to each one of the pieces of news, while the upper index h refers to the target variable, which is next quarter's GDP growth. In practice, the updated information set may contain not only additional data points but also revisions for past values.

![](http://i.imgur.com/dIX2Pnd.png)
![News](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/news.png)

As shown in the examples, the graphical interface proposed allows users to  understand how the forecasting revisions can be decomposed in terms of the news components for the various indicators. The news with the largest impact will be quickly identified in a barchart.

###Steps: Archive, Refresh and Update forecasts
Open the workspace that contains your model and double click on it.  Only one model can be activated at a time and its name will appear in the menu bar next to "statistical models". By clicking on its name, you will have the following options:

- Refresh
- Archive
- Remove last archive
- Unlock

Here, we assume that we are happy with the model and we want to start using it. Before finishing the analysis and **exiting the program**, click on `Archive` and, very important, **save the workspace**.  The Archive action, which freezes the model and the data, needs to be saved so that it can be accessed next time you want the model to update the forecasts on the basis of new data. In our examples, the model was archived at the end of November of 2017. 

One month later, at the end of December of 2017, our dataset is updated. In order to make the model read that new data and update the forecasts, we simply have to click on the `Refresh` option. 

Once this is done, we can go to the tab  `NEWS` and click on *Weights* to visualize the updated forecast together with the previous one.  The weight of each piece of news at updating the forecast for each period, which is represented in the equation below, is displayed in the form of a table.  

![](http://i.imgur.com/iX4NNfM.png)
![newsequation](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/newsequation.gif)

![](http://i.imgur.com/CyDOlhC.gif)
![Refresh](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/RefreshNews.gif)

Also within the tab  `NEWS`, you can click on *Impacts* to see how the forecasting revision, i.e. the new forecast minus the previous one, is decomposed in terms of the news. Thus, the table contains the impacts, which are given by the weights of the news times their size. Below, you will find two examples where we analyse the contribution of the different news at forecasting for both German GDP and the euro area aggregate. 

###Example 1: Updating euro area GDP ###
This example shows that there are many indicators contributing to the update of the nowcast for GDP over a horizon of one year, starting from the last quarter of 2016.  The first column in the table represents the periods for which we have data releases. The news is the difference between the second and third columns, i.e. the expected value of the data release minus the actual value. The impacts displayed in the remaining columns represent the product of the weights displayed in the equation above and the news. If you scroll down, you will be able to see which indicators happen to have the largest contribution for this particular update.
![](http://i.imgur.com/yFCMgpW.gif)
![EANews](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/EAGDP_Update.gif)


###Example 2: Updating German area GDP ###
This second example is identical to the previous one. The same explanations apply. We simply look at a different variable, German GDP growth. In this case, the contribution of the various indicators at updating German GDP is different than in the previous example, even if both updates are generated simultaneously with the same model.
![](http://i.imgur.com/0AjA6uA.gif)
![GermanNews](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/DEGDP_Update.gif)

