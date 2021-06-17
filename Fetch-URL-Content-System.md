Ori has a built in system to fetch URL content, headers and status codes. The system also supports multiple simultaneous URLs with different headers, get, post and cookie parameters.

Each request once complete contains a Result object with the Body, Headers, Status Code and a boolean "Completed". See \Origin\Utilities\Fetch\Result for more info.

# Basic Single URL Usage:
    use \Origin\Utilities\Fetch\Request;

    $request = new Request();
    $request->URL('https://google.com');
    if($request->Fetch()){
        echo $request->Result()->Body();
    }

# Customizing Requests

Each request can be customized so that it has a set of parameters to send to the target URL. The system will handle all of the formatting for you even if your URL already contains some parameters and you wish to add more.

Available methods include:

- GetParameters (hashed array... EG: array('id' => 2)
- PostParameters (hashed array ^)
- Headers (hashed array ^)
- UserAgent (string of the user agent you wish to use. The system provides a simple default).
- HeaderCallback (for running your own custom function for each header).
- Cookie (if you already have an existing cookie and would like to use that for this request)
- Fragment (the # after the url... without the #)

# Doing multiple simultaneous requests (SIMPLE)

If you have an array of URLs you wish to fetch and don't need to provide any special parameters (get, post, etc...) you can do it like such:

    use \Origin\Utilities\Fetch\MultiRequest;

    $urls = array(
        'https://google.com',
        'https://yahoo.com'
    );

    $multi = new MultiRequest();
    if($multi->FetchResults($urls)){
        foreach($multi->Requests() as $request){
            $url = $request->URL(); // Get the request URL.
            $content = $request->Result()->Body(); // Get the content for the request.
        }
    }

# Doing multiple simultaneous requests with different parameters.

    use \Origin\Utilities\Fetch\Request;
    use \Origin\Utilities\Fetch\MultiRequest;

    $multi = new MultiRequest();
    
    $google = new Request();
    $google->URL('https://google.com');
    $google->PostParameters(array(
        'test' => '1',
        'name' => 'John Smith'
    ));
 
    $yahoo = new Request();
    $yahoo->URL('https://yahoo.com');
    $yahoo->GetParameters(array(
        'pizza' => 'pepperoni'
    ));

    $multi->AddRequest($google);
    $multi->AddRequest($yahoo);

    // At this point you can either iterate over the results:
    if($multi->Fetch()){
        foreach($multi->Requests() as $request){
            $url = $request->URL();
            $content = $request->Body();
        }
    }

    // or you can grab the results directly if you have the original objects.
    $google_content = $google->Result()->Body();
    $yahoo_content = $yahoo->Result()->Body();

# Sharing cookies between requests.

Often you'll end up needing to store a cookie from one request and use it on the next request (say if you're logging into a site with this utility). Here's how you'd do that.

    use \Origin\Utilities\Fetch\Request;

    $login_url = 'https://ipqualityscore.com/login/submit';
    $data_url = 'https://ipqualityscore.com/dashboard';
    
    $login = new Request();
    $request->URL($login_url);
    $request->PostParameters(array(
        'email' => 'getbent@yahoo.com',
        'password' => 'asedtgqw424f',
    ));
    
    if($request->Fetch()){
        $get_data = new Request();
        $get_data->URL($data_url);
        $get_data->Cookie($request->Cookie()); // Assign cookie from previous request to new request.
        if($get_data->Fetch()){
            $result = $get_data->Request()->Body(); // Yay
        }
    }

There are dozens of other uses not covered by this tutorial.