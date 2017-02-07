ViSH uses various metrics for different purposes such as calculating popularity scores, calculating quality scores and sorting search results by relevance to the search query. Different parameters of these metrics can be customized by a ViSH instance in order to give more importance to some criteria to the detriment of other criteria. This section describes the ViSH Metrics, the different parameters of these metrics that can be customized in a ViSH instance and how to do this customization.

All customizable parameters of the ViSH metrics can be changed by using the [application_config.yml](https://github.com/ging/vish/wiki/Setting-up-a-ViSH-instance:-The-application_config.yml-file). Please, read the [Setting up a ViSH instance: The application_config.yml file](https://github.com/ging/vish/wiki/Setting-up-a-ViSH-instance:-The-application_config.yml-file) section before continuing. All settings related to metrics should be included inside the _metrics_ key.  
In the following table, all the possible parameters that can be customized inside the  _metrics_ key are described:  



| Key           | Description | Default value |
|:-------------|:-------------|:-------------:|
| popularity     | Parameters of the metrics used by ViSH to calculate popularity scores. These are the scores used, among other things, to sort objects by popularity. | |
| popularity[resources]| Parameters of the metrics used to calculate popularity of resources. All weights should sum to 1. | |
| popularity[resources][w_fVisits] | Weight of the frequency of visits | 0.6 |


&nbsp;  