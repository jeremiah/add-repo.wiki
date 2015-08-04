Welcome to the add-repo wiki! The add-repo tool is designed to add a new git repository to a remote host. This is merely a bit of convenience and doesn't really do much more than add a git repo. 

TODO

- Test the URL and bail out if it doesn't exist.
- Create a web interface to this script
- Edit relevant stanza in /etc/apache2/sites-available
- Add pure perl git calls as opposed to capturex system calls
- Stop Test::More from complaining when you don't run tests, like with the -h flag
- Should bail out if you're running a test run without having an svn repo created first
- Allow for simply adding a remote and then populating the repo remotely.
- Add tooling for installing like a proper Perl module