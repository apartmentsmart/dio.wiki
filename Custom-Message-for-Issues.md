## How to customize email message content for different advocacy issues 

This somewhat hacky method to customize email message for different advocacy issues utilizes a switch and if statement based on the aho url to customize email message text in 2 places: the contact congress form users complete and the actual text content submitted to congress members' online forms.

### User form

In the angular/html code in the `www/partials/message-form.html` file, beginning around line 77, there are angular ng-switch directives for the email subject and message respectively. Add 2 more ng-switch-when div elements for the custom subject and message displayed to users completing the contact congress form. 

### Email message content

In the js code in the `www/js/helpers/message-form.js` file, beginning around line 99, there is a js anonymous function assigned to makeMessageInfo. If conditionals test the aho url and return the subject and message content. Add another if block for the subject and message content for the new issue.
