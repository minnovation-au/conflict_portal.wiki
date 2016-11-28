**Start**
***


The start page is titled ‘start’. When a conflict page is loaded into the browser with the title “start”, the plugin will force the theme to bypass the Yes/No section of the template and also create a new secure session id using the PHP session_regenerate_id(); function. 

This should be the first page of all questionnaires using this plugin.

**Outcomes Page**
***


The outcomes page is titled ‘outcomes’. When a conflict page is loaded with the title “outcomes”, the plugin will load the outcomes for all questions that have been answered yes during a particular session and display on the right hand side of the conflict display box.

This should be the last page of all questionnaires using this plugin. 

**Save Results Page**
***


The save results page is titled ‘save results’. The save results page is an optional page to allow users to save their results into the database. This allows users to enter their name and other information and save it against their session ID for future reference.

When a conflict page is loaded with the title “save results” the plugin will bypass the usual right colum of the page template and load the save results form. This form is located in the file includes/template_save.php. 

When an email address is added, an email will also be sent to the address used on the form for the users own records.
