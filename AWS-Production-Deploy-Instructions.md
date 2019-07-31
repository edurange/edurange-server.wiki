**IMPORTANT:** _This process has been largely automated in the project [edurange-deploy](https://github.com/edurange/edurange-deploy)_. This guide is still useful as context as to what that process is doing.

# Launch AWS Instance
* Create a keypair
* Go to "Launch Instance" button
* Select Ubuntu Server 16.04 LTS
* Select medium tier instance (T3.medium)
* Click through the dialogs until you arrive at the Launch button (the defaults are O.K.)
* Select the keypair you created for the final step (or use the existing cloud-edurange-server key)
* Log in after your instance started with whichever keypair you chose!

# Install Ruby
* Update your server `sudo apt-get update && sudo apt-get install -y curl gnupg build-essential`
* Add RVM's trusted keypairs `sudo gpg --keyserver hkp://pool.sks-keyservers.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB`
* Add the ubuntu user to the RVM group `sudo usermod -a -G rvm $(whoami)`
* Install the latest version of ruby `rvm install ruby && rvm --default use ruby`
* Install bundler `gem install bundler --no-document`
* Install nodejs `sudo apt-get install -y nodejs`

# Install NGINX & Passenger
* Add passenger's APT repository to our list of trusted repos `sudo apt-get install -y dirmngr gnupg`
* Add the GPG keys `sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7`
* Add the ability to add packages over HTTPS `sudo apt-get install -y apt-transport-https ca-certificates`

# Enable the Passenger NGINX module
* Remove the comment character from the line `# include /etc/nginx/passenger.conf`
* Restart NGINX `sudo service nginx restart`
* Validate the installation `sudo /usr/bin/passenger-config validate-install`
* Check that NGINX has started the passenger core process `sudo /usr/sbin/passenger-memory-stats` You should see NGINX processes as well as passenger processes`

# Add a user
* `sudo adduser edurange` (password: pa55w0rd, room: PCC, phone: 666-666-6666)

# Pull Edurange codebase
* First make the directory `sudo mkdir -p /var/www/edurange && cd /var/www/edurange && sudo chown edurange: .`
* Then do a git clone `sudo -u edurange -H git clone git://github.com/edurange/edurange-server .`
* Make sure when you `su` to the edurange user you use a login shell, you can do it like so `sudo -u edurange -H bash -l`
* Assets like images, client side scripts, and stylesheets must be precompiled before running edurange. Do this by running `bundle exec rake assets:precompile RAILS_ENV=production AWS_REGION=... AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... DEVISE_SECRET_KEY=...` Unfortunately, this is because these environment variables are required to be set in order to run the assets:precompile rake tast.
* Start the delayed jobs background process. `RAILS_ENV=production AWS_REGION=... AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... DEVISE_SECRET_KEY=... ./delayed_job_start`

# Data import

You may want to import data from an existing deployment of `edurange-server.` You will need to supply `./db/production.sqlite3` and the contents of `data/production`

# Sources
* [Installing Ruby](https://www.phusionpassenger.com/library/walkthroughs/deploy/ruby/ownserver/nginx/oss/install_language_runtime.html)

* [Installing Passenger + Nginx](https://www.phusionpassenger.com/library/walkthroughs/deploy/ruby/ownserver/nginx/oss/xenial/install_passenger.html)

* [Deploying App](https://www.phusionpassenger.com/library/walkthroughs/deploy/ruby/ownserver/nginx/oss/xenial/deploy_app.html)

* [Using Free Let’s Encrypt SSL/TLS Certificates with NGINX](https://www.nginx.com/blog/using-free-ssltls-certificates-from-lets-encrypt-with-nginx/)
