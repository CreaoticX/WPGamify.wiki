# Action Hooks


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
### cp_module_%%module name%%_activate
Called after the module is activated

### cp_module_%%module name%%_deactivate
Called after the module is deactivated

### cp_admin_modules
Called at the end of the modules admin page.