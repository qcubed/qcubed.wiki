**Work in progress.**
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
		CURLOPT_URL => 'https://hooks.slack.com/services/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',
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