# Action Hooks

Parameters are listed in the order they are provided by the hook.

***

## cp_admin.php
### cp_admin_pages
Called during action admin_menu after the Cube Points admin pages are loaded.

***

## cp_admin_add_points.php
### cp_admin_add_points
Called at the end of the function loading the html and javascript for the add points section in the admin.

***

## cp_admin_config.php
### cp_config_process
Called after cp_admin_form_submit is submitted.  Called after form elements are saved.

### cp_config_form_general
Called while admin form is loading at the end of the General Section.

### cp_config_form_points
Called while admin form is loading at the end of the Points Settings

### cp_admin_config
Called while admin form is loading at the end of the form.

***

## cp_admin_logs.php
### cp_admin_logs
Called after the points log is out pointed.

***

## cp_admin_manage.php
### cp_admin_manage
Called at the bottom of user points manage page.

***

## cp_admin_modules.php
### cp_module_%% Module Name%%_activate
Called after the module is activated. %% Module Name%% is the name of the module.

### cp_module_%% Module Name%%_deactivate
Called after the module is deactivated. %% Module Name%% is the name of the module.

### cp_admin_modules
Called at the end of the modules admin page.

***

## cp_core.php
### cp_log 
Parameters:
* $type =>
* $uid => 
* $points => Points awarded
* $data => 

Called after the points are logged into the database.

### cp_module_%% Module ID%%_activate
Called when a module is activated.  %% Module ID%% is the module id.

***

## cp_hooks.php
### cp_comment_add
Parameters:
* $cid => Comment ID

Called during the comment_post, comment_unapproved_to_approved, comment_trash_to_approved, and comment_spam_to_approved actions.  Called before points are awarded for posting a comment.

### cp_comment_remove
Parameters:
* $cdata->comment_ID => Comment ID

Called during the comment_approved_to_unapproved, comment_approved_to_trash, and comment_approved_to_spam actions.  Called before points are awarded for a comment that is removed. 

***

## cp_logs.php
### cp_logs_description
* $result->type => Type of points awarded
* $result->uid => 
* $result->points => Points awarded
* $result->data => 

Called during the output of the point award logs in each description field of the table.

***

## cp_widgets.php
### cp_pointsWidget_before
Called by the points widget to display a user's points before the text of the widget is outputted.

### cp_pointsWidget
Called by the points widget to display a user's points immediately after the points are outputted.

### cp_pointsWidget_after
Called by the points widget to display a user's points after the text of the widget is outputted.

### cp_topUsersWidget_before
Called by the top users widget before the text of the widget is outputted.

### cp_topUsersWidget_after
Called by the top users widget after the text of the widget is outputted.

***

## wpbadgedisplay.php
### openbadges_shortcode
Called in the shortcode to display a badge > for other plugins  to add more shortcodes that can optionally be added to the params array 