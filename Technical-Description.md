**The plug in**

The installable plugin file is called ciportal.zip

The plugin contains
•	Approximately 1185 lines of code
•	6 x Files
•	1 x core functions
•	3 x layout templates
•	1 x CSS
•	1 x Scripts

Directory structure of the plugin

•	index.php (Contains core code)
o	includes folder
♣	template_includes.php (overrides default single.php)
♣	template_search.php (contains search page layout)
♣	template_save.php (contains save details form)
o	js folder
♣	search.js (contains several scripts for search page)
o	css folder
♣	search.css (contains stylesheets for search page layout)


**How it works**

•	After installing the plugin, Conflict of Interest is hooked in the left column with the dashboard and others tools. 

•	Conflict of Interest plugin bypasses the themes default single.php template file and loads it’s own templates for “Conflict” custom post types.

•	Conflict of Interest plugin adds a yes/no option to each post type and a “next” button that allows the user to step through the sequence of conflicts. The default option is “Yes”

•	The page template is broken up into 2 parts, the main content (A) and the issues to consider (B). 

•	The first one is for the content to be displayed in the left column of the page

•	The second one editor is for the ‘Issues to consider’ section and it will be displayed in the right column of the page. 

•	The third one is for the ‘outcome’ to displayed. In the start page there is no any outcome so it is left blank. However, in other page like direct interest page, close association page and so on, we have added the outcome that need to be displayed at the end of all the questions have been answered.

•	After you make the changes, you need to update the page so that the any changes made can be saved and is reflected in the webpage.

•	You can add the page as per the requirement and give the title, add the content and the next URl (the next page).

