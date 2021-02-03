[Home](Home)

Notes on configuring the post type are included in the code with @todo notes. You can review the two sample files [here](https://github.com/DiscipleTools/disciple-tools-plugin-starter-template/tree/master/post-type). 

## Setting up the `loader.php` file

The core elements of the post type are defined in the $modules array.

```
$modules["starter_base"] = [
        "name" => "Starter",
        "enabled" => true,
        "locked" => true,
        "prerequisites" => [ "contacts_base" ],
        "post_type" => "starter_post_type",
        "description" => "Default starter functionality"
    ];
```

- Name and description are self explanatory. Just update the values.
- Enabled is the default state of the module. This can be changed by an admin in the administrative area. 
- Locked means it is required and cannot be disabled.
- post_type is the key for the post type you are creating. It cannot have any spaces or hyphens, and must use underscores, if it is two or more words. Make sure to chose a post type key that is not used by other plugins, i.e. trainings or contacts or groups.
- prerequisites defines what other modules needs to be loaded before this one. 'contacts_base' is a safe prerequisite to use so that all expected dependencies are available. 






## Setting up the `base-setup.php` file

