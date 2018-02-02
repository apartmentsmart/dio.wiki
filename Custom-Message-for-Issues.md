## How to customize email message content for different advocacy issues 

This somewhat hacky method to customize email message for different advocacy issues utilizes a switch based on the aho url to customize email message text in 2 places: the contact congress form users complete and the actual text content submitted to congress members' online forms.

### User form

In the angular/html code in the `www/partials/message-form.html` file, beginning around line 77, there is an angular ng-switch directive. Add another ng-switch-when div element for the custom message displayed to users completing the contact congress form. 
