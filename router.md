The router is what takes URLs (EG: /my/awesome/page) and calls a specific namespace, class and function when that URL is accessed.

The router uses a settings file (hidden/config/routes.json) to determine where to send visitors. The settings file looks like this:

     	{
     	     	"routes" : {
	     		"*" : "Home/Index/Main",
	     		"404" : "Home/NoRoute/Main",
                        "test" : "Home/Test/Example"
	     	}
     	}

## Required Routes

- * = the index page. 
- 404 = the page users get sent to when they hit routes that don't exist.

## Structure

### URL Structure

The keys of routes (left side, EG: *, 404 and test) above represent the URL the user entered without a leading /. So if you wanted to add a new route for /invoices this would be "invoices".

The key can contain variable placeholders. Placeholders are designated with a : before the route and can be labeled anything. Placeholders actual values are passed to your function.

Example:

Route key: invoice/:id
Route user visits: http://yoursite.com/invoice/33
Your function will get passed a variable with the value of '33'.

Multiple placeholders can be used in a single route and their values will be passed to your function in order from left to right.

### Controller Structure.

The values of routes (right side, EG: Home/Index/Main, Home/Test/Example) represent the code path that will be executed when the user hits a given url. All controller classes must be in the includes/Controllers folder. 

The code path is broken down like this:

    Folder/Class/Function

So if the user hit the test route above the following file would be executed: includes/Controllers/Home/Test.php and the function Example() would be executed. If the Class or Function does not exist the user will be redirected to the 404 page.

### Notes: 

- Multiple layers of folders may be utilized. That said I rarely find this necessary.
- If your routes file is not valid json a "weird" error may be thrown pertaining to Settings. Eventually I should fix this.
- If you are using Ori in a sub directory routes will not work until you update includes/Library/Origin/Router/Router.php on line 27 and replace / with your subdirectory with a trailing slash.

## Rerouting

Occasionally you will have a controller function in one file that needs to send the user to another route preferably without having to do a redirect. You can do that like such:

    use \Origin\Router\Router;
    Router::Get()->Route('new/route');

Route must match the key in router.json.