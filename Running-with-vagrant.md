# Running with Vagrant

Starting with Rubber 2.5.0 it's now possible to use Rubber as a [Vagrant](http://www.vagrantup.com/) provisioner.  This means your can test out your Rubber configuration in locally created clusters before going live on a remote cloud service.  Testing locally can often be faster and far cheaper than invoking a remote staging server.

## Installing the Plugin

In order to use the Rubber provisioner, you need to first install the Rubber plugin for Vagrant like so:

`$ vagrant plugin install rubber`

To verify the plugin installed correctly, you can run:

`$ vagrant plugin list`

You should see an entry for 'rubber' along with the version number.  Note that there's no requirement to keep this in sync with the version of Rubber you're using in your project.  However, if there are improvements or bug fixes made to the Vagrant hooks, you'll need to update the plugin.  Updating the plugin works the same way as installing it.  Just run `vagrant plugin install rubber` again.

## Configuring Rubber in your Vagrantfile

We try to provider sane defaults for everything.  If you don't configure anything, by default Rubber will run in the 'vagrant' RUBBER_ENV/RAILS_ENV and will configure your instance to whatever you have set up for the `staging_roles` value in your project's base Rubber configuration.  However, if you'd like to customize your configuration, you can.

