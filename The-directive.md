I created a much shorter and better solution for this common problem then everything I found while looking around so I'm putting it up. This is used mainly to work around the lack of maxlength and .length support for the native input type="number".

Here it is:

app.directive('numbersOnly', function() {
	return function(scope, element, attrs) {
		element.bind("keydown keypress", function(event) {
			var charCode = (event.which) ? event.which : event.keyCode;
			if (charCode > 31 && (charCode < 48 || charCode > 57)) {
				event.preventDefault();
			}
		});
	};
});