Although we have `revert.sh` to recover builds, it does not always succeed. This page is to help you if you need to roll back and the automation is failing.

To roll back `ce-deploy` builds you need to know the following things:
* the location of the code
* the location of the symlink for the live site
* (sometimes) the location of the database backups
* (sometimes) the database name and credentials

## Paths
Paths are set in the `_init` role and are rarely overridden, although they can be so do check repo variables if you're not sure. To figure out the default paths you need these variables:
* `project_name`
* `build_type`
* `deploy_user` - found in the `ce-deploy-config` implementation for the deploy server, almost always `deploy`

The key paths are:
* [`deploy_base_path`](https://github.com/codeenigma/ce-deploy/blob/1.x/roles/_init/tasks/main.yml#L9) - defaults to `/home/{{ deploy_user }}/deploy/{{ project_name }}_{{ build_type }}`
* [`live_symlink_dest`](https://github.com/codeenigma/ce-deploy/blob/1.x/roles/_init/tasks/main.yml#L34) - defaults to `{{ deploy_base_path }}/live.{{ project_name }}_{{ build_type }}') }}`

So if `project_name` is `acme-website` and the `build_type` is `dev` then the paths would be:
* `/home/deploy/deploy/acme-website_dev`
* `/home/deploy/deploy/acme-website_dev/live.acme-website_dev`

## Standalone servers
On standalone servers the deployment method is always the same, thus so is rollback. The `/home/deploy/deploy` directory will be full of sites and within each site directory (e.g. `acme-website_dev`) there will be numbered builds. The link at the path defined in `live_symlink_dest` will be pointing to the last successful build (note, this may not be the latest build if builds have been failing).

If you are using the rolling database management strategy then to roll back you just delete the link at the path defined in `live_symlink_dest` and recreate it pointing at the build directory you desire, for example to re-point the link to build `26` I would just do this:

```bash
sudo rm /home/deploy/deploy/acme-website_dev/live.acme-website_dev
sudo ln -s /home/deploy/deploy/acme-website_dev/acme-website_dev_build_26 /home/deploy/deploy/acme-website_dev/live.acme-website_dev
```

It is a good idea to clear caches. With Drupal this can be achieved with `drush` doing a cache rebuild (`drush cr`) - for other applications see their respective documentation. Reloading or restarting PHP is usually a good idea too, in case of opcode caching. If you need to restore a database (next section) then do the cache rebuild after that step.

## Database handling
In most cases [`mysql_backup.handling` will be set to `rolling`](https://github.com/codeenigma/ce-deploy/blob/1.x/roles/database_backup/database_backup-mysql/defaults/main.yml#L3). If this is the case there will be nothing to do, each build has its own database so simply moving the link will make it use the correct previous database.

### Restoring databases
If the `handling` is set to `dump` then things are a little more involved. This is unusual, but can be the case to save disk/cost or speed up build times. In this case you need to know the dumps directory location. This is set in [`mysql_backup.dumps_directory`](https://github.com/codeenigma/ce-deploy/blob/1.x/roles/database_backup/database_backup-mysql/defaults/main.yml#L4) and is usually not overridden, but again, check project variables to be sure. To follow our example, assuming the path isn't altered we would expect the dump files to be here:
* `/home/deploy/shared/acme-website_dev/db_backups/mysql/build`

Note they are on the `shared` directory. For standalone servers this doesn't matter, but this directory will be mounted storage on ASGs and other types of highly available server layouts, so this makes the dumps available to all servers.

You will also need to know the database name and credentials so you can restore the database. These can be found in `settings.php` for Drupal, for other applications check their docs. For Drupal the `settings.php` file can be found somewhere like this:
* `/home/deploy/shared/acme-website_dev/acme-website_dev_build_26/web/sites/default/`

Note, `web` might be different and is often set in the `webroot` variable in the code repo in `common.yml` like this:
* https://gitlab.ce-deploy1.codeenigma.net/web/ce-www/-/blob/dev/deploy/vars/common.yml#L4

Alternatively, you can also use `drush` to restore the database. If you move the symlink first then the built-in `drush` MySQL handling will use the correct database and you can use `drush sql:cli` instead of the `mysql` CLI to restore the database, then you don't need to hunt for credentials.

The dumps will be numbered in the same way as build directories, so all you need to do is deflate and restore the dump corresponding to the code you intend to restore, e.g. if you are linking to `build_26` then restore database `26` as well.

## ASG rollbacks
Rollback on ASGs depends on [the `deploy_code.mount_type` variable](https://github.com/codeenigma/ce-deploy/blob/1.x/roles/deploy_code/defaults/main.yml#L24). If this is set to `tarball` you can use the same method as for standalone servers, but not forgetting to do it on each web server. To get a list of web servers you can run `ansible-inventory --graph` from the `ce-deploy` directory on the respective deploy server. Once you have done that you will need to re-pack the tarball and copy it up to the correct location on the shared directory so future ASG events use the correct code.

### SquashFS
Todo

## Hotfixes
On standalone servers and ASGs using the `mount_type` of `tarball` you can just edit the code, remembering to do so on each web server in an ASG and also clear caches. Restarting PHP isn't  bad idea either, to clear any opcode caching. As before, ensure you recreate the tarball and copy it to shared to future proof autoscaling events.

### SquashFS
Todo