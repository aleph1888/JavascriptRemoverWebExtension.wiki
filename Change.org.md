Developing road map:

1) Take a look to [Change.org repository on Github](https://github.com/change). Say hello on [Change.org developers's forum](https://groups.google.com/forum/#!forum/change-org-api).  


2) Get an API key on [developer's site](https://www.change.org/developers/api-key) to make HTTP request to their PHP server.
 - KEY 7d28c145e1263dd16dd5da75b0c2136ae0621709300c3d2c57e501a99ffe171e
 - SECRET (fake) 0fb0c4561f65d53c2013c72cd2938a8fd23f7529dfd51d85472a1958db47a7e6

 2.1) Visit old PHP [API DOCS](https://github.com/change/api_docs/blob/master/v1/documentation/index.md) for examples and tutorials. 
 2.2) Visit the (unoficial?) Javascript [API Repository](https://github.com/vbuck/change-js-api) 


3) Get an opened petitions list by offering *sign* button.

 3.1) [API petitions](https://github.com/change/api_docs/blob/master/v1/documentation/resources/petitions.md)  

 3.2) Use causes:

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