Our custom system for booting scenarios is large and difficult to maintain.
Currently it processes our configuration files (scenario yaml files and chef recipes) into the mostly correct sequence of calls to AWS.
Many other open source/commercial products do something similar: use a declarative representation of cloud infrastructure to actually deploy it.
Instead of maintaining our own, we could look into these alternatives which might allow us to focus on more important things like building scenarios and improving the user experience.

* [terraform](https://www.terraform.io/docs/providers/aws/index.html)
* docker-compose

To explore these possibilities:
* [ssh inception implemented in terraform](https://github.com/edurange/terraform_ssh_inception).
* [ssh inception implemented in docker/docker compose](https://github.com/edurange/docker_ssh_inception)

unsolved problems:
* tying together the state of the external system (eg terraform/sshinception/whatever's view of the world) with our state.
  - we currently show the user the state of each "instance" but if an instance is entirely defined within a third party tool, how/should we expose those internals to the user.
