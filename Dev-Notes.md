## Setup
- Download the Git Repo
- Install MAMP
- Install Wordpress
    - At the end of your config.php add the code below

***Code to add to config.php***

    if (!defined('WP_ENV')) {
      // scripts.php checks for values 'production' or 'DEV'
      define('WP_ENV', 'DEV');
    } 
    
## Notes
- Homepage template file in theme: wp-content/themes/glp/front-page.php
- Admin sidebar icons: wp-content/themes/glp/inc/type-....php 'menu_icon' => 'dashicons-...'
- https://github.com/GlobalLives  
  
**WordPress**
- http://globallives.org/wp-admin/
- WP homepage edit location: http://globallives.staging.wpengine.com/wp-admin/post.php?post=8&action=edit
- To Edit the footer boxes go to Appearance>Widgets
- Events templates wp-content/themes/glp/events and tribe-events