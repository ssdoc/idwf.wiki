Example : request by [requestJs](https://github.com/request/request)

```
var options = {
	url: 'http://tpa.sandbox.travelio.com/properties/search?name=Green',
	method: 'GET',
	headers: {
		'hipClientId': 'xxxxxxxxx',
		'hipAccessToken': 'yyyyyyyyy'
	}
};
request(options, function (error, response, body) {
	if (!error && response.statusCode == 200) {
		console.log('json',body);
	} else {
		console.log('err',body);
	}
});
```