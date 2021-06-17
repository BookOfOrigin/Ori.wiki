To jump start Ori simply clone the repo, chmod 777 templates_c, hidden/config/local, hidden/config/cache, hidden/keys, hidden/locks and hidden/logs. If you're going to be using a database configure it in hidden/config/databases.json.

## Add a new route:

1. Edit hidden/config/routes.json add a route that looks like this:

    "test" : "Home/NewController/Test"

2. Go to includes/Controllers/Home.
3. Create a file "NewController.php".
4. In the file create a class like such:

     <?php
      namespace Controllers\Home;

      class NewController {
            public function Test(){
                 echo "test";
            }
      }

5. Go to http://yoursite.com/test and you should see your test page.

## Additional notes

The other systems in Ori are useful for making things easier, but are not required.