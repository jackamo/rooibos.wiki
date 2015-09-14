## What, not working?

From your machine, 

    vagrant ssh

#### is the shell right?

It should have a shell prompt like:

    (mdid)vagrant-ubuntu-trusty-64:/home/vagrant/mdid
    $

The `(mdid)` means that you're in the correct python environment. If there is no `(mdid)` before the `vagrant` then you need to activate the virtual env like so:

    workon mdid

If that has an error try `source 

## is the mysql stuff there?

If mysql is configured ok, this command:

`mysql --user=rooibos --password=rooibos -v -e "show grants; show tables;" rooibos`

should result in something like this:

```
| Grants for rooibos@localhost                                                                                                     
| GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER ON *.* TO 'rooibos'@'localhost' IDENTIFIED BY PASSWORD <secret> |
| GRANT ALL PRIVILEGES ON `rooibos`.* TO 'rooibos'@'localhost'                                                                     

show tables

+-------------------------------------+
| Tables_in_rooibos                   |
+-------------------------------------+
| access_accesscontrol                |
| access_attribute                    |
| ...  (a bunch of lines deleted)     |
| util_ownedwrapper                   |
| workers_jobinfo                     |
+-------------------------------------+




## set up the mdid run server

./manage.py migrate rooibos --noinput
./manage.py migrate --noinput
./manage.py createcachetable cache
./manage.py collectstatic --noinput