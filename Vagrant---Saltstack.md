Clone [doubleleft/hook](https://github.com/doubleleft/hook.git) repository, in your `/Projects` dir and cd into it.

Have a look in Vagrantfile and customize it for your needs.

Type:

```bash
vagrant up
```

In order to deploy in a production server with [Saltstack](https://github.com/saltstack/salt), make sure you already have Salt installed. You can install it like this:

```bash
curl -L https://bootstrap.saltstack.com | sudo sh
```

Our salt formula accept some parameters. By default it should work out of the box in a Vagrant environment. The default values are setup like this:

```yaml
project_path: /vagrant
project_username: vagrant
proj_name: myproject
domain_name: localhost
```

If deploying through command line, you can customize this values like this:

```bash
cd your/directory/root/project
sudo salt-call -c salt state.highstate pillar='{project_path: your/directory/root/path, project_username: your-ssh-username, proj_name: hook, domain_name: hook.mydomain.com}'
```

If you are deploying inside vagrant itself through [vagrant-linode](https://github.com/displague/vagrant-linode), [vagrant-digitalocean](https://github.com/smdahlen/vagrant-digitalocean) or [vagrant-aws](https://github.com/mitchellh/vagrant-aws) for example, you could fill the salt pillar arguments right into `Vagrantfile`, like this, for ex:

```ruby
  config.vm.provision :salt do |salt|
    salt.minion_config = "salt/minion"
    salt.run_highstate = true
    salt.colorize = true
    salt.pillar({
      "project_path" => "/srv/www/hook",
      "project_username" => "ubuntu",
      "proj_name" => "hook",
      "domain_name" => "hook.mydomain.com"
    })
  end
```
