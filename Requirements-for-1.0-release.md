NB this is for a release of Zookeepr independent of LCA.

## For the benefit of users

* There is a demo.zookeepr.org instance set up, with some data and one user for each role, which resets every 24 hours.
* There is basic documentation describing the basic concepts of all functionality.
* The default config doesn't include LCA-specific functionality. (but it should be module/s that can be easily enabled)
* There is a plain generic theme enabled by default.
* There are no links in menus to pages that don't exist (pages should be created at install, or probably, the menus should have the links removed).
* Any feature that currently has the answer "you write some sql..." will have a web-based way of completing that task.

## For the benefit of sysadmins

* Automated deployment script
* Web-based installer?
* Components used are up to date (eg Pylons 1.0)
* Support for:
  * Debian/Ubuntu server (versions?)
  * Postgres DB
  * Apache + paster
  * Apache + mod_wsgi
  * (Nginx + fastcgi?)

## For the benefit of would-be contributors

* There is a test suite, which has tests, which everyone expects to always pass. New features and bug fixes should be submitted with tests.
* There is a continuous integration server which checks the tests on each commit to master.
* Support for i18n (ie people can supply a translation, not that anyone has)
