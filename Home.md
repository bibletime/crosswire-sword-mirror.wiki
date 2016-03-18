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

# Updating

To update one may use
```sh
git svn fetch
git push --force --mirror origin
```

# Issues
If this repository is not properly updating or there are other issues with it, please contact us on the #bibletime channel on the FreeNode IRC network.