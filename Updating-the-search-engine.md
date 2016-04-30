1. Ensure the webserver has an `xml` folder on the root of the website. Recall that pages on the Ruskin website are converted from XML documents into HTML documents using XSLT. This `xml` folder on the root of the website is where a copy of these XML files should be stored. **NOTE:** only current XML files should be stored in this folder. Any old XML files should be removed when content on the website is updated.
2. **Completely delete the contents of this folder so that outdated XML files are not accidentally indexed as part of the search results.**
3. After deleting the old XML files in this folder, upload your current collection of XML files. These should be the **exact** XML files were used to generate the current website with XSLT.
4. Visit the search engine's update tool in your browser, at `http://english.selu.edu/humanitiesonline/ruskin/search/update.php` Enter the password for the update tool. This should be the password that you specified in your `config.php` file.
5. Wait for the update tool to completely finish. The update process will run for approximately two minutes, and progress will be shown as the update tool is running. Once the update tool is finished, it will display "Parsing complete!" at the bottom of the page.
6. **IMPORTANT:** Verify that the update tool was able to successfully update the search engine's database. Under the "Parsing complete!" message, several statistics will be shown. Verify that these statistics seem appropriate, **and ensure that there are 0 database errors**. For example, a successful update might show the following important statistics:  
`Documents indexed: 160`  
`Keywords indexed: 3496`  
`Empty keywords: 4`  
`Handshift keywords that were skipped: 5`  
`Keywords that were inside of other keywords and were merged: 23`  
`Identical keywords that were skipped after appearing multiple times in the same document: 4850`  
`Documents skipped due to malformed XML: 1`  
`Documents skipped that were missing on website (such as some drawings/figures that have not yet been added to the showcase): 58`  
`Documents skipped due to a connectivity issue with the server: 0`  
`Documents skipped that were not needed (in the witnesses folder on the site): 22`  
`Database errors: 0`  