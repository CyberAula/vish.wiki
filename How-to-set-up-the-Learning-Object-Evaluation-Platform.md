LOEP (Learning Object Evaluation Platform) is a web platform which aims to facilitate the evaluation of educational resources. It is also open source and the code is available [here](https://github.com/agordillo/LOEP).  

* A LOEP instance can be used in a ViSH application to:
  * Allow end users to evaluate the resources of the platform using web forms.
  * Provide different evaluation forms depending on the user (student, teacher, ...).
  * Allow to appoint reviewers to evaluate the resources.
  * Generate quality metrics based on the evaluations in order to:
    * Enhance the search engine.
    * Allow the recommender system to provide enhanced recommendations.
    * Improve the original metrics used by ViSH to generate the views.
  * Generate automatic alerts for resources with low quality (customizable).
  * Resource filtering feature based on quality (customizable).

This section explains how to set up ViSH to use a LOEP platform in order to provide evaluation and quality metric services.  

1. <a href="#loep_use">Use an already deployed LOEP instance</a>
2. <a href="#loep_install">Set up a new LOEP instance</a>


## <a name="loep_use">Use an already deployed LOEP instance</a>
  
1. First off, you should go to the LOEP instance and log in with a user with administrator role.
2. Go to the menu and click on: **Applications -> Add New**.  
3. Create a new application with name 'ViSH' and callback 'http://_{your_ViSH_domain}_/loep'. For instance, for a ViSH application deployed in http://vishub.org, this value would be http://vishub.org/loep.
4. After create the application, copy the 'Authentication Token' value.
5. Open the application_config.yml file, and include and uncomment the following lines:

  ```bash
  loep:
    domain: "loep_domain"
    api_version: "v1"
    app_name: "ViSH"
    auth_token: "secret_loep_token"
    repository_name: "ViSH"
  ```

  In domain you should include the domain in which the LOEP platform is operating.  
  The app_name should be the name of the application in LOEP (ViSH in this case).  
  The auth_token should be the 'Authentication Token' copied on the step 4.  
  Repository name is an informative value to be stored in LOEP. You can choose the name you desired.  

6. Restart the server
```bash
  rails s
```

  

## <a name="loep_install">Set up a new LOEP instance</a>

To set up a new LOEP instance follow the installation instructions of the [LOEP wiki](https://github.com/agordillo/LOEP/wiki).  
Once the new LOEP instance has been succesfully deployed, you should follow the the instructions of the <a href="#loep_use">Use an already deployed LOEP instance</a> section.  