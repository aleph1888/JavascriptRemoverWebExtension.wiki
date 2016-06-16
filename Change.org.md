Developing road map:

1) Take a look to [Change.org repository on Github](https://github.com/change).  


2) Get an API key on [developer's site](https://www.change.org/developers/api-key) to make HTTP request to their PHP server.

 2.1) Visit [API DOCS](https://github.com/change/api_docs/blob/master/v1/documentation/index.md) for examples and tutorials.  


3) Get an opened petitions list by offering *sign* button.

 3.1) [API petitions](https://github.com/change/api_docs/blob/master/v1/documentation/resources/petitions.md)  

 3.2) Use causes:
  ***
  var $causes = array(
    'an' => 'Animals',
    'cj' => 'Criminal Justice',
    'ed' => 'Education',
    'en' => 'Environment',
    'gr' => 'Gay Rights',
    'hc' => 'Health',
    'hr' => 'Human Rights',
    'ht' =>'Human Trafficking',
    'im' => 'Immigrant Rights',
    'us' => 'Poverty in America',
    'sf' => 'Sustainable Food',
    'wr' => "Women's Rights",
    );

4) Show signing form for a single petition.  


5) Offer user CRUD.

 5.1) [API users](https://github.com/change/api_docs/blob/master/v1/documentation/resources/users.md)  


6.) Offer Organizations capabilities.

 6.1) [API organizations](https://github.com/change/api_docs/blob/master/v1/documentation/resources/organizations.md)