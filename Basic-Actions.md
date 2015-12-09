 
##Opening an _existing workspace_##
 
A workspace can contain a large number of models. Let's consider a dynamic factor model for the euro area proposed in the empirical application of one of the reference papers in the field of nowcasting. The largest model proposed by [Banbura and Modugno (2010)](https://www.ecb.europa.eu/pub/pdf/scpwps/ecbwp1189.pdf) accounts for the comovements of 101 indicators in terms of only five factors, r=5, following a VAR(p) with p=2. 

Open the workspace **BM2014_JAE**, which contains three different versions of the same model. They only differ because of the sample used for the estimation of its parameters and the optimization method used to maximize the likelihood: 

###1. Open a Model ###

- The first one has been **_estimated_** with the first vintage of data used in the **_forecasting_** exercise proposed by the authors, which corresponds to October 1999. The estimation method is mainly based on a numerical optimization algorithm.
- The second model is exactly the same. The only difference is that it will be estimated using the Expectation-Maximization (EM) algorithm.
- The last model is again identical, but it is estimated using the whole sample. 

Before proceeding, make sure you are aware that the long name we have chosen to 

 ![OpeningModel](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/OpenModel.gif) 
 

Users can specify and estimate as many different models as desired. 

###2. Refreshing the data to be read by the model ###
Here, we assume that the input data has already been refreshed in you Excel file. Now, such data has to be read by the model in order to update the forecasts. In this video, you can see that the data appears with the label "frozen", which disappears after the "refresh" action has been executed.  

 ![RefreshData](https://github.com/nbbrd/jdemetra-nowcasting/wiki/images/RefreshData.gif) 
 

The option, "archive" can be used to freeze the data, but it locks the model at the same time. A model that is locked cannot be re-estimated and its specification cannot change. This is a way to make sure that someone borrowing the model does not change its properties accidentally. As it will be explained later on, re-estimating the model parameters is not necessary before updating the forecasts. 

**Tip:** Archived models can be "unlocked" in order to re-estimate their parameters, but also to change their specification (N, r, and p). The "remove last archive" option redefines the model specification and data that had been saved before the last archive action.

