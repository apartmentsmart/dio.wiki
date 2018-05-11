## How to customize email message content for different advocacy issues 

This somewhat hacky method to customize email message for different advocacy issues utilizes switch and if statements based on the aho url to customize email message text in 3 different files: the contact congress form users complete, the actual text content submitted to congress members' online forms, and the "thanks" message displayed to users after successful form submission.

### User form

In the angular/html code in the `www/partials/message-form.html` file, around lines 56 and 91, there are angular ng-switch directives for the email subject and message respectively. Add 2 more ng-switch-when div elements for the custom subject and message displayed to users completing the contact congress form. 

### Email message content

In the js code in the `www/js/helpers/message-form.js` file, beginning around line 99, there is a js anonymous function assigned to makeMessageInfo. "if" conditionals test the aho url and return the subject and message content. Add another "if" block for the subject and message content for the new issue.

There is at least one custom issue message, so please use that as a model for adding more custom messages.

### Thanks message content 

(trying a static page here instead of below for Active Campaign - see [commit a353cfd](https://github.com/apartmentsmart/dio/commit/a353cfdb2dd90bc9da1425e2002daa553cd9e284))

If not using active campaign - read below for incorporating custom thanks message within angular app.

In the angular/html code in the `www/partials/thanks.html` file, beginning around line 5, there is an angular ng-switch directive for the "thanks" message viewed by users after submitting a message to their congress members. Add a new ng-switch-when div element for each issue for which you wish to diplay a custom thanks message.
