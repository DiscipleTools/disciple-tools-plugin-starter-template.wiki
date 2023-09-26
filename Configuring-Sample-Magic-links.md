# Configuring Sample Magic links

## Post Type magic link

This type of magic link is connected to a post type.

There are `@todo` comments in the `magic-link/magic-link-post-type.php` file that will guide you on what to do here.

To see the example of where and how these links are used 

1. go to the url `/starter_post_type` at your domain.
2. Create a new starter post
3. scroll down to the "Magic links" tile.

This is where you can see the magic links attached to this post type.

`dt_details_additional_section` function defines what this section looks like
`dt_details_additional_tiles` function defines the contents of the help section for this magic link

This type of magic link can be used to give non users the ability to make changes on any post type in a controlled manner. See the magic link docs for more information [Magic Link Docs](https://disciple.tools/user-docs/magic-links)

## User Magic links

This type of magic link is connected to a user.

There are also `@todo` comments in the `magic-link/magic-link-user-app.php` file that will guide you through what to do

To see the example of where and how these links are used

1. In the cog menu in the disciple tools navbar click on settings
2. Use the contents links or scroll down to the Apps/Your Apps section
3. Click on the toggle to activate the link, and use the buttons to visit/copy the link

The magic link will be destroyed and a new one created each time the link is deactivated and activated.

This type of magic link provides a mechanism to create a simple interface for a user to manage their assigned contacts/groups for example

See the magic link docs for more information [Magic Link Docs](https://disciple.tools/user-docs/magic-links)