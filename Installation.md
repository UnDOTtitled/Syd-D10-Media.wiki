
##  Requirements

- [DDev](https://ddev.readthedocs.io/en/stable/) - This provides the local development environment
- Node.js (min version 12.x)

## Installation

1. From the Pantheon dashboard, Under Un.titled Organization create a [new site](https://dashboard.pantheon.io/site/create-site/cms)
	- Choose Custom Upstream
        - On https://dashboard.pantheon.io/site/create-site/cms/custom-upstreams choose Syd D10 Media [upstream_id=0a212bc9-7321-44b3-bd2d-c184ee775317]
        - Choose a concise name for the project
	- Set the region to `European Union`
2. Once complete, visit the dashboard, hit `Visit development site` and install Drupal
	- Choose `Use existing configuration` on the profile selection screen
	- Set username to `dp_admin`, and email to `dp_admin@un.titled.co.uk`, ensure a [secure password](https://passwordsgenerator.net/) is used
	- Make sure the credentials are saved to [TClients](http://tclients.wclprod.com/)
3. Once installed, in the Pantheon dashboard set the site to run in `Git` mode
4. Create a backup in the Pantheon dashboard (you can leave this running whilst you continue the next steps)
5. Clone the repo to your local machine
6. Change project name in `.ddev/config.yaml` & Run `ddev start`
7. Once the container is running, run `ddev composer install`
8. Edit `./.ddev/config.yaml` L15 to contain your Terminus machine code, e.g:
```yml
web_environment: ['TERMINUS_MACHINE_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxx']
``` 
9. Edit `./.ddev/providers/pantheon.yaml`, updating the project name on L42, e.g.
```yml
project: <pantheon_site_name>.dev
```
10. Run `ddev restart`
14. Ensure your changes to `./.ddev/config.yaml` aren't tracked in the repo, i.e.
```
git update-index --assume-unchanged .ddev/config.yaml
```
11. Once complete, run `ddev pull pantheon` (Note: if you haven't run this elsewhere in your current session, you'll be prompted to run `ddev auth ssh`, this is a once per session task)
12. Run `ddev drush cr`
13. Update `./webpack.mix.js` L10 to contain your local development url, e.g.
```js
const hostname = '<site_name>.ddev.site'
```
14. Add, commit & push all changes to the repo 🍻

### Drush & composer
- Using drush & composer commands via `ddev` is just a case of running `ddev composer x` or `ddev drush y`

## Theming & local development
- Replace the contents of  `./web/sites/development.services.yml`  with:
```yml
parameters:
  http.response.debug_cacheability_headers: true
  twig.config:
    debug: true
    auto_reload: true
    cache: false
services:
  cache.backend.null:
    class: Drupal\Core\Cache\NullBackendFactory
```
- Add the following lines to the top of `./web/sites/default/settings.ddev.php`
```php
$settings['container_yamls'][] =  DRUPAL_ROOT  .  '/sites/development.services.yml';
$config['system.performance']['css']['preprocess'] =  FALSE;
$config['system.performance']['js']['preprocess'] =  FALSE;
$settings['cache']['bins']['page'] =  'cache.backend.memory';
$settings['cache']['bins']['render'] =  'cache.backend.memory';
$settings['cache']['bins']['dynamic_page_cache'] =  'cache.backend.memory';
```
- Run `ddev drush cr` to clear caches and allow the changes above to take effect

### Theme build tools
- Run `npm i` from the site root directory
- Run `npm start` to begin local development
- Run `npm run-script production` before adding/commiting/pushing to the repo
