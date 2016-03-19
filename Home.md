# Creating the mirror repository

This is how this Git mirror for the original Sword SVN repository at crosswire.org was created (more or less):

```sh
git svn clone https://crosswire.org/svn/sword --stdlayout --preserve-empty-dirs --prefix=svn/ sword-mirror.git
# while true; do git svn clone https://crosswire.org/svn/sword --stdlayout --preserve-empty-dirs --prefix=svn/ sword-mirror.git && break; done
mv sword-mirror.git/.git sword-mirror.git.new
rm -rf sword-mirror.git
mv sword-mirror.git.new sword-mirror.git
cd sword-mirror.git
rm index # staging info not needed
nano config
# Remove duplicate config lines like
#   branches = branches/*:refs/remotes/svn/*
#   tags = tags/*:refs/remotes/svn/tags/*
# and change core.bare to true
mv refs/heads/master refs/heads/trunk
echo 'ref: refs/heads/trunk' > HEAD
sed -i -e 's_refs/heads/master_refs/heads/trunk_g' info/refs
git remote add origin git@github.com:bibletime/crosswire-sword-mirror.git
git config --add remote.origin.push 'refs/remotes/svn/*:refs/heads/*'
git fsck --strict # just in case
git push --force --mirror origin
```

## Notes
We did not use `--authors-file=` for this mirror, but if you ever need such a file for `git svn`, you can use this one:
```
(no author) = Unknown author <somebody@crosswire.org>
benpmorgan = Ben Morgan <benpmorgan@gmail.com>
charcoal = Karl Kleinpaste <karl@kleinpaste.org>
chrislit = Chris Little <chrislit@crosswire.org>
dglassey = Daniel Glassey <danglassey@ntlworld.com>
dmsmith = DM Smith <dmsmith@crosswire.org>
dtrotzjr = David Trotz <dtrotzjr@sbcglobal.net>
greg.hellings = Greg Hellings <greg.hellings@gmail.com>
jansorg = Joachim Ansorg <joachim@ansorgs.de>
joachim = Joachim Ansorg <joachim@ansorgs.de>
lefticus = Jason Turner <lefticus@gmail.com>
mdbergmann = Manfred Bergmann <bergmannmd@wet.de>
mg = Martin Gruner <mg.pub@gmx.net>
mgruner = Martin Gruner <mg.pub@gmx.net>
refdoc = Peter von Kaehne <refdoc@gmx.net>
scribe = Troy A. Griffitts <scribe@crosswire.org>
sterling = Andrew Sterling Hanenkamp <sterling@hanenkamp.com>
tbiggs = Terry Biggs <tbiggs@infinet.com>
trampster = Daniel Hughes <trampster@gmail.com>
tuhlmann = Torsten Uhlmann <tuhlmann@unknown>
willthimbleby = Will Thimbleby <wjt100@york.ac.uk>
```

# Updating

To update one may use
```sh
git svn fetch
git push --force --mirror origin
```

# Issues
If this repository is not properly updating or there are other issues with it, please contact us on the #bibletime channel on the FreeNode IRC network.