Layout is Ori's custom class for calling upon smarty without having to instantiate a smarty object everywhere it is a [singleton](singleton). It is most frequently (and should almost always) be called from a [Controller](controller) class.

## Use statement

    use \Origin\Utilities\Layout;

## Display a template

Layout presumes your template files are in templates/. As such it uses relative paths based on templates/.

    Layout::Get()->Display('index.tpl'); // Will load up templates/index.tpl. 

You could call up a subfolder like this:

   Layout::Get()->Display('subfolder/test.tpl');

Note: Calling display will exit this any code after Display() is called will be ignored.

## Get the HTML of a template.

Occasionally it can be useful to get the HTML of a template instead of displaying that content to a user (EG: for sending an html email). This can be done like this:

    $html = Layout::Get()->ToHTML('example.tpl');

## Assign a variable to a template.

You may find it useful to pass variables to your smarty templates. You can do this via Assign(); Example:

    Layout::Get()->Assign('variable_name', $variable);

Note: You must call assign before Display() or ToHTML().

## Javascript Includes

A feature of the base template is that you can pass an array of Javascript files to smarty and it will add them at the bottom of the page.

    Layout::Get()->Javascript(array('custom'));

## Style Includes

A feature of the base template is that you can pass an array of Style files to smarty and it will add them at the bottom of the page.

    Layout::Get()->Style(array('custom'));

## Template suggestions.

I suggest having a header.tpl and footer.tpl which are included at the top/bottom of each regular tpl file. This way the site you're developing can have the same header/footer on every page.

     {include file='header.tpl'}
     
     <!-- Your HTML HERE -->
     
     {include file='footer.tpl'}

## Always available variables.

- $route - Contains the key of your route (EG: the URL the user is currently visiting) - See [router](router)