
This is for developers, not for users.

##  How do I retrieve updated contents of Airsonic?

Jpsonic has a slightly different file structure from Airsonic.

However, since history is managed by git, in most cases automatic merging is possible.


It is easy to perform incremental updates and diff checks during development.

#### Please clone.

	git clone https://github.com/jpsonic/jpsonic.git

#### Please fetch airsonic.

	cd jpsonic/
	git remote add upstream https://github.com/airsonic/airsonic.git
	git fetch upstream

#### Can you see  both airsonic branches and jpsonic branches?

	git branch -a

	* master
	  remotes/origin/HEAD -> origin/master
	  remotes/origin/master
	  remotes/origin/release
	  remotes/upstream/685-705-testing
	  remotes/upstream/fix_translations
	  remotes/upstream/master
	  remotes/upstream/release-10.1
	  remotes/upstream/release-10.2
	  remotes/upstream/release-6.2
	  remotes/upstream/update_translations

#### Can you see both airsonic tags and jpsonic tags?

	git tag

	v10.0.0
	v10.0.1
	v10.1.0
	v10.1.1
	v10.1.2
	v10.2.0
	v10.2.1
	v100.0.0
	v6.0.1
	v6.1
	v6.1-alpha1
	v6.1.beta1
	v6.1.beta2
	v6.2
	v6.2.1
	v6.2.beta1
	v6.2.beta2
	v6.2.beta3
	v6.2.beta4


#### It should be easy to merge!
	git merge upstream/master
