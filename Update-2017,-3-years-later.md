# Update 2017 notes

In the few years since a code update to fixamfm, Google has integrated AppEngine with a raft full of other technologies.  Surely these are good things.  The old way of managing AppEngine application construction featured **appcfg** and nowadays the *preferred* way is to use the newer [Google Cloud SDK](https://cloud.google.com/sdk/docs/overview) which features **gcloud**.  Therefore, much of the README instructions that have deployment advice use **appcfg**.  Fortunately, or not, google still provides the older AppEngine SDK that still has appcfg at the centerpiece.  You can get both kinds of SDKs at the download page: <https://cloud.google.com/appengine/docs/standard/python/download>

## Mac OSX Snow Leopard 10.6.11 notes

The Google notes indicate that Snow Leopard has python2.7 but that appears to not be the case for me.  

> /usr/bin/python -V
> Python 2.6.1

..however we do have python 2.7 via MacPorts which looks like this:

> ls /opt/local/bin/python*
> /opt/local/bin/python2.7	/opt/local/bin/python2.7-config /opt/local/bin/pythonw2.7

..but MacPorts leaves the default **python** as the Apple provided python.  Macports did make the PATH point to the Macports bin directory:

> echo $PATH
> /opt/local/bin:/opt/local/sbin:/usr/bin:/bin:/usr/sbin:/sbin:/usr/local/bin:/usr/X11/bin

..but the Macports python binary is named python2.7  Trying to make a link from /opt/local/bin/python2.7 to /opt/local/bin/python will change the default python to Macports python which is version 2.7.1 which will be enjoyed by the AppEngine SDK:

> sudo ln -s /opt/local/bin/python2.7 /opt/local/bin/python

> which python

> /opt/local/bin/python

> python -V

> Python 2.7.13


Its very likely that Apple keeps this machine at python 2.6.1 for a reason and so removing that link during non-AppEngine activity is probably a good idea.  

Installation goes like this:

* Downloading the AppEngine SDK at <https://cloud.google.com/appengine/docs/standard/python/download>
* copying the .dmg file into the **Applications** folder
* double clicking on the .dmg file and answering **Yes** and accepting default choices
* entering password for symlinks
* checking installation directory shows good results:

> ls /usr/local/google_appengine
<pre>
BUGS			VERSION			backends_conversion.py	dev_appserver.py	google			php_cli.py		wrapper_util.py
LICENSE			_php_runtime.py		bulkload_client.py	download_appstats.py	lib			remote_api_shell.py
README			_python_runtime.py	bulkloader.py		endpointscfg.py		new_project_template	run_tests.py
RELEASE_NOTES		appcfg.py		demos			gen_protorpc.py		php			tools
</pre>

## Strange repair api_port 3009

After much troubles (20 minutes) I was able to start fixamfm with this command:

> sudo  dev_appserver.py app.yaml --api_port 3009 

I learned on [SO](http://bit.ly/2cWbiAp), about here, at the bottom, where it suggests api_port fixed it: <https://stackoverflow.com/questions/16688582/failed-to-start-devlopment-server-binderror-unable-to-find-a-consistent-port>.  

This experience causes me to remember that there has always been some funny business when deploying the local dev_appserver GAE for testing and development. 

During the 20 minute troubles, I also checked to see that I have the modules listed in app.yaml, these ones:

* jinja2
* markupsafe
* lxml

..and used pip to verify:

sudo pip install jinja2
sudo pip install markupsafe
sudo pip install lxml

..and I now recall how nice pip is and how nice Macports is.  

The fixamfm application starts and works successfully with the original App Engine SDK for Python version 1.9.57 - 2017-07-11, found here: <https://cloud.google.com/appengine/docs/standard/python/download> on August 21 2017, eclipse day.  Yay!