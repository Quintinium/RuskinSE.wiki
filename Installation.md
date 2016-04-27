1. Copy the `/search` folder onto the root of the website. The path should be `http://english.selu.edu/humanitiesonline/ruskin/search/`
2. If this is your first time installing the Ruskin search engine, navigate to the `/search` folder on your server and **rename** the configuration file from `config.new.php` to `config.php`. You should skip this step if your webserver already has a `config.php` file in the `/search` folder.
2. Review the search engine's configuration settings in `/search/config.php`. Be especially sure that your MySQL password is correct, or otherwise the search engine will not be able to access the database.
3. Specify a new password to use for the search engine's update tool by editing `/search/config.php`. You will use this password to access the search engine's update tool.
4. On the root of the server, modify the `navigation.inc.php` file and change line #16 **from this**:  
`<span><a href="http://english.selu.edu/humanitiesonline/ruskin/index.php">Home</a><span>`  

  **To this:**  
  `<?php include('search/navbox.php'); ?>`  
`<span><a href="http://english.selu.edu/humanitiesonline/ruskin/index.php">Home</a><span>`  
5. Congratulations, the search engine is now installed! Be sure to follow the [update guide](https://github.com/Quintinium/RuskinSE/wiki/Updating-the-search-engine) before using the search engine.