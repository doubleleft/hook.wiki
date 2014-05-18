To deploy on OpenShift, it's only necessary to upload `/api/` directory that's in dl-api repository.

    git clone git@github.com:doubleleft/dl-api.git ./dl-api-temp
    mv ./dl-api-temp/api ./dl-api-openshift
    rm -R ./dl-api-temp
    cd dl-api-openshift

Create a PHP-5.4 app from [OpenShift console](https://openshift.redhat.com/app/console/application_types?tag=php)

    git remote add origin ssh://53791a514382ec417500014f@php-dlapi.rhcloud.com/~/git/php.git/

Create a deployment hook to install `composer` dependencies.

    mkdir -p .openshift/action_hooks

Deployment hook file: **.openshift/action_hooks/deploy** (needs `chmod +x`)

    #!/bin/bash
    # Credits: http://stanlemon.net/2013/03/22/composer-on-openshift/

    export COMPOSER_HOME="$OPENSHIFT_DATA_DIR/.composer"

    if [ ! -f "$OPENSHIFT_DATA_DIR/composer.phar" ]; then
        curl -s https://getcomposer.org/installer | php -- --install-dir=$OPENSHIFT_DATA_DIR
    else
      php $OPENSHIFT_DATA_DIR/composer.phar self-update
    fi

    ( unset GIT_DIR ; cd $OPENSHIFT_REPO_DIR ; php $OPENSHIFT_DATA_DIR/composer.phar install )

Push your application to deploy:

    $ git push origin master

Live demo: [http://php-dlapi.rhcloud.com/](http://php-dlapi.rhcloud.com/)