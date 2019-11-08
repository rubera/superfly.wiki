h1. Superfly setup

h2. Get the repo

<pre>
$ git clone https://github.com/payneteasy/superfly.git
</pre>

h2. Create database

Grant for user sso all privileges on sso database

<pre>
CREATE DATABASE `sso` DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
GRANT ALL PRIVILEGES ON sso.* TO 'sso'@'localhost' IDENTIFIED BY '123sso123' WITH GRANT OPTION;
</pre>

Make sure you use correct username and password.

h2. Set some system variables

<pre>
export SSO_PASSWORD=db-user-password
export SOURCE_DIR=full-path-to-superfly-sql-src
</pre>

Example:

<pre>
export SSO_PASSWORD='strong-password'
export SOURCE_DIR=~/superfly/superfly-sql/src
</pre>


h2. Install database scheme and run migrations

<pre>
cd $SOURCE_DIR
./all_mi.sh
./all-proc.sh
</pre>

Now you should be able to login at http://localhost:8085 with following credentials:

<pre>
username: admin
password: 123admin123
</pre>

*TODO:*

bq. how to change admin password?


h2. Adding subsystem

It is very important to have "Landing URL" ending with "/j_superfly_sso_security_check". Example:

<pre>
http://localhost:8084/j_superfly_sso_security_check
</pre>

|!2019-11-08_11-18-55.png!|

After the subsystem is created you will be able to get (or reset) it's main token (on "Edit subsystem" page):

|!2019-11-08_11-24-03.png!|



h2. Adding new user

Before adding user you have to:
# Create role
# Create group
# Assign actions to the group

*Important notes*

bq. Assign actions to your role only via groups. Do not assign actions directly to role.

bq. Actions transferred to Superfly automatically when your application (subsystem) started.

After these steps are completed you can create user with the appropriate role.
