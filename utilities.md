There is a utilities class included with Ori. This contains functions that are commonly used to solve problems that occur on most projects.

## RandomString ($length = 10)

Returns a random string of $length, by default 10.

## Uploads

Returns an array of files uploaded by user, but in a friendly format. I highly suggest you use this over the default $_FILES. Print the array, you'll see how much friendlier it is.

## JSONExit ($message = null, $success = false, array $values = array(), $boolean = true);

It's occasionally necessary to output a JSON response for an API or javascript event. This function allows you to do that.

    - $message - A message to the end user.
    - $success - Boolean success/failure.
    - $values - array of values you'd like to pass back with the response.
    - $boolean - Should the response return a boolean success/fail (true) or a 0/1 (false). By default true.

## Human File Size ($bytes)

Takes a number of bytes and converts it into a human friendly file size (EG: 2 GB)

## ValidateMD5 ($md5)

Does this look like a valid MD5. Boolean response.

## ValidateSHA1 ($sha1)

Does this look like a valid SHA1. Boolean response.

## FetchURLContent ($url, array $parameters)

Fetches a URL's content like file_get_contents(), but allows you to pass a hashed array of post parameters.

## Get IP

Get the currently connected user's IP.

## Validate Email ($email)

Is this email valid? Boolean response. Needs updating.

## Base62Encode ($data)

Ever wanted to convert data into base 62? EG: only letters and numbers? Here you go.

## Base62Decode ($data)

Converts aforementioned string back into data.