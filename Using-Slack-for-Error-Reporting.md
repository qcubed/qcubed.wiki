[Slack](http://slack.com) is a team messaging system and are quite popular among companies, especially because they allow you to use the service for free (of course with some restrictions). One of the best features of Slack is their easy-to-use-and-understand API.

Using Slack API, you can programmatically send error messages to a person or a channel (channels are like group; search their documentation to understand more). To use this feature, you should have a slack team and have the permission to add integrations. You should read the documents for [Introduction to messaging](https://api.slack.com/docs/messages) and [Incoming Webhooks](https://api.slack.com/incoming-webhooks) *after using Slack for sometime (to make sure that you understand well enough how the service works)*. Then you can head to [Add Custom Integration](https://my.slack.com/apps/build/custom-integration) and select the **Incoming WebHooks** and follow the procedure to create a new webhook integration. Once the process is complete, you should have a **_WebHook URL_**.

Now, go to your `vendor/qcubed/framework/assets/php/` directory inside your installation. Create a new file named `error_page_slack.php` and paste the code below. _Do not forget to replace the WebHook URL_ (mentioned as `'https://hooks.slack.com/services/XXXXXXXXX/YYYYYYYYY/ZZZZZZZZZZZZZZZZZZZZZZZZ'`) with the WebHook URL Slack gave you while creating the integration. Remember that the code below will post to the `errors` channel, so you must have a channel with that name (or you can change the channel name in the file content shown here).

```
<?php
	/*
	 * error_page include file
	 *
	 * expects the following variables to be set:
	 * 	$__exc_strType
	 * 	$__exc_strMessage
	 * 	$__exc_strObjectType
	 * 	$__exc_strFilename
	 * 	$__exc_intLineNumber
	 * 	$__exc_strStackTrace
	 *
	 * optional:
	 * 	$__exc_strRenderedPage
	 *  $__exc_objErrorAttributeArray
	 */

	$__exc_strMessageBody = htmlentities($__exc_strMessage, null, null, false);
	$__exc_strMessageBody = str_replace(" ", "&nbsp;", str_replace("\n", "<br/>\n", $__exc_strMessageBody));
	$__exc_strMessageBody = str_replace(":&nbsp;", ": ", $__exc_strMessageBody);
	$__exc_objFileArray = file($__exc_strFilename);

	$strPostInfoArray = array(
		"channel"    => "#errors",
		"username"   => "QCallerException Handler",
		"text"       => "Exception thrown",
		"icon_emoji" => ":red_circle:"
	);

	// Fill in the Line source
	$strPostInfoArray['text'] .= "\n" . '*Request URL*: ' . "http://$_SERVER[HTTP_HOST]$_SERVER[REQUEST_URI]" ;
	$strPostInfoArray['text'] .= "\n" . '*Requesting IP*: ' . $_SERVER['REMOTE_ADDR'] ;
	$strPostInfoArray['text'] .= "\n" . '*Exception Type*: ' . $__exc_strType ;
	$strPostInfoArray['text'] .= "\n" . '*Message*: ' . $__exc_strMessage ;
	$strPostInfoArray['text'] .= "\n" . '*Source File*: ' . $__exc_strFilename ;
	$strPostInfoArray['text'] .= "\n" . '*Line Number*: ' . $__exc_intLineNumber ;
	$strPostInfoArray['text'] .= "\n" . '*Message Body*: ' . $__exc_strMessageBody ;
	$strPostInfoArray['text'] .= "\n" . '*Call Stack*: ' . "\n```\n" . $__exc_strStackTrace . "\n```\n" ;
	$strPostInfoArray['text'] .= "\n" . '*Source*: ';
	$strPostInfoArray['text'] .= "\n" . '```';
	for ($__exc_intLine = max(1, $__exc_intLineNumber - 5); $__exc_intLine <= min(count($__exc_objFileArray), $__exc_intLineNumber + 5); $__exc_intLine++) {
		if ($__exc_intLineNumber == $__exc_intLine){
			$strPostInfoArray['text'] .= sprintf("[%s]:%s", $__exc_intLine, ($__exc_objFileArray[$__exc_intLine - 1]));
		}else{
			$strPostInfoArray['text'] .= sprintf(" %s :%s", $__exc_intLine, ($__exc_objFileArray[$__exc_intLine - 1]));
		}
	}
	$strPostInfoArray['text'] .= '```' . "\n";

	// Prepare the CURL object
	// Get cURL resource
	$curl = curl_init();

//	echo json_encode($strPostInfoArray);

	// Set some options - we are passing in a useragent too here
	curl_setopt_array($curl, array(
		CURLOPT_RETURNTRANSFER => 1,
		CURLOPT_URL => 'https://hooks.slack.com/services/XXXXXXXXX/YYYYYYYYY/ZZZZZZZZZZZZZZZZZZZZZZZZ',
		CURLOPT_POST => 1,
		CURLOPT_POSTFIELDS => json_encode($strPostInfoArray),
		CURLOPT_HTTPHEADER => array("Content-Type: application/json")
	));
	// Send the request & save response to $resp
	$resp = curl_exec($curl);

	// Close request to clear up some resources
	curl_close($curl);

	header("HTTP/1.1 500 Internal Server Error");
?>

<?php
	//*/
?>
<!DOCTYPE html>
<?php
	if (stristr($__exc_strMessage, "Invalid Form State Data") !== false) {
		// It was a invalid form state data
		echo 'You should probably refresh or re-login to the site.';
	}
?>

<html>
<head>
	<title>Error</title>
</head>
<body>
An Error occurred
</body>
</html>

```

Once you are done, go to your `configuration.inc.php` and change the definition of the `ERROR_PAGE_PATH` named constant by changing it to: `define('ERROR_PAGE_PATH', __PHP_ASSETS__ . '/error_page.php');`.

Now, when an exception is thrown which can be handled by QCubed (a `QCallerException`, for example), then you will receive a well formatted error message in Slack! 

That makes sure you do not have to keep track of error log files and you get to know as and when an error occurs (live reporting) and have a team handle them efficiently! 

Hope this helped!