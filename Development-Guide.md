To maintain a clean codebase with well documented contributions, we will use the following development guide. We aim to keep code as DRY (don't repeat yourself) as possible at all times. If you ever find yourself copy-and-pasting any part of the the project, it may be a good time to write some more reusable code.

## Style guide

### PHP
Function and variable names should be in lowercase, with words underscore delimited. Keep function and variable names short and easy to understand. Don't sacrifice readability for length.
~~~php
<?php
function add_styles() {
    // ...
}
~~~

Write semantic HTML whenever possible! Use a combination of headings (`<h1>, <h2>?, ... `), paragraphs (`<p>`), etc., wherever appropriate.
~~~html
<div class="header-main">
    <a class="header-main-left" href="<?php echo home_url(); ?>"><?php bloginfo('name'); ?></a>
    <nav class="site-nav">
        <div class="menu-wrapper">
            <?php
            $args = array("theme_location" => "primary", "container" => "ul", "menu_class" => "nav-links");
            wp_nav_menu($args);
            ?>
        </div>
        <ion-icon class="menu-toggle" name="menu-outline" size="large"></ion-icon>
    </nav>
</div>
~~~

### CSS
CSS classes and ids should written in lowercase using `-` to delimit words. 
~~~css
.nav-bar {
    width: 100%;
}
~~~


## Commit
Commit messages should be formatted as follows

`<type>: <description>`

*Examples:*
```
feat: create nav bar
feat: update background image
style: update site color palette
```

Common commit types include `feat`, `fix`, `style`, `refactor`

## Create new branch and pull request

It is a good practice to protect the `master`/`main` branch from direct commits. When working on a feature, create a new branch, write and commit any new code to the feature branch, and then raise a pull request from the branch. Each feature should have a single branch associated to it (and better yet, an associated issue on JIRA...).

### Feature branch names
Feature branches can be named `<uniqname>/[(#<issue number>)|(<feature-name>)]`.

*Examples:*
```
jfaro/#2                // jfaro completes a feature that addresses issue #2 on JIRA
jfaro/create-nav-bar    // jfaro creates the nav bar
```

### Pull Request
Use same format as for commits (*see above*) in title of PR. Add any relevant comments. Request view from other team members.