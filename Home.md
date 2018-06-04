Once the plugin is installed and activated per the `Readme.md` instructions, a button to insert the shortcode into a blog post  should now be visible in both the HTML and Visual editors.

### Embedding a Tableau Server View using the Visual Editor
1. Click the editor button with the Tableau icon: ![Tableau icon](https://github.com/maid0marion/Tableau-Wordpress-Plugin/raw/master/tableau-plugin/tinymce/tableau/img/tableau.png) 
2. In the window that opens (see screenshot below), enter the required fields for the **Server** domain (e.g., `public.tableausoftware.com`), **Workbook** name, and **View** name.  If the workbook or worksheet view names have spaces, be sure to remove these just like they are in the full server url.
3. The other parameters in the window are optional, but it is highly recommended to also enter values for the display width and height.  Click **OK** when ready to insert the shortcode into the blogpost entry.
4. When the post is saved the interactive Tableau Server view should now display in the blogpost entry.

![Screenshot of TinyMCE popup](https://github.com/maid0marion/Tableau-Wordpress-Plugin/raw/master/tableau-plugin/Screenshot-1.png)

_Screenshot of window that opens when selecting the Tableau editor button in the Visual editor_

_NOTE:_ If you need to change any parameters after the shortcode has been added, it is easiest to simply edit the shortcode displayed in the editor after clicking **OK** in the pop-up window.

### Embedding a Tableau Server View using the HTML Editor
1. In the HTML editor, click the button named, `Tableau`. The shortcode will be inserted into the blogpost entry at the current cursor location (see screenshot below).  
2. Enter the parameters as appropriate according to the same guidelines listed in the section above on embedding a Tableau Server view using the Visual editor. 
3. When the post is saved the interactive Tableau Server view should now display in the blogpost entry.

![Screenshot of using Tableau shortcode in HTML editor](https://github.com/maid0marion/Tableau-Wordpress-Plugin/raw/master/tableau-plugin/Screenshot-2.png)

_Screenshot of shortcode inserted into the blogpost entry when selecting the `Tableau` button in the HTML editor_

### Available Tableau Server Embed Parameters
To view the default values of the optional embed parameters, please see the  
[table of available embed parameters](http://onlinehelp.tableausoftware.com/current/server/en-us/embed_list.htm) in the Tableau Server 7.0 Administrator Guide.  This is also the table that was used to determine which embed parameter options to include in this Tableau plugin for Wordpress.