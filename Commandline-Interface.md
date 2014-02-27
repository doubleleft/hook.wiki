To install `dl-api` commandline interface, enter `commandline` directory, and run `sudo make`. 

You need [composer](http://getcomposer.org) globally available on your $PATH.

Global scope:
---

- `apps`: List all applications
- `app:new <application-name>`: Create a new application.

Application scope:
---

For application scope, you may provide `--app <app-name>` or create a file called `.dl-config` on your root, identifying your admin credentials and endpoint.

- `config`: List all app configurations
- `config:set`: Set a configuration to app.
- `config:remove`: Remove configuration from app.
- `db:seed [<seed-file>]`: Execute seeds file.
- `generate:observer <collection-name>`: Generate observer class for collection events.
- `generate:route <method> <path>`: Generate a custom route for the application.
- `generate:template <template-name>`: Generate HTML template.
- `key:new`: Create a new key to application.
- `module:remove <module-name>`: Remove a module from application
- `module:upload`: Upload a module to application
- `modules`: List all application modules

Options:

- `--app <argument>`: Application name
- `--json`: JSON output. Useful to automate/integrate CLI workflow.
- `--endpoint <argument>`: Define host endpoint. Default: http://dl-api.ddll.co/
- `--debug`: Enable HTTP debugging.
- `--config`: Define an alternative config file name
