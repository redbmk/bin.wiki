# TL;DR

If you don't like reading or just want a reminder you can get the gist here. If you want more details on the setup and my thought process, skip this section.

This is intended for people who:

1. manage (or would like to manage) multiple domains and/or subdomains on a single server;
2. would like to secure their websites with TLS;
3. are using (or would like to use) nginx; and
4. are running linux

With the [update-certs](https://github.com/redbmk/bin/blob/master/update-certs) script you can easily add a secure website to your server.

### Setup

1. Install [certbot](https://certbot.eff.org/)
2. Clone [this repo](https://github.com/redbmk/bin)
3. `sudo mkdir -p /var/www/.well-known`
4. `sudo mkdir -p /etc/sslcerts && sudo openssl dhparam -out /etc/sslcerts/dhparam.pem 2048`
5. Use something like [this sample nginx config](https://github.com/redbmk/bin/blob/master/.sample.nginx.conf) (change example.com to your domain)
6. Follow [these instructions](http://askubuntu.com/a/159009/23482) to add yourself to sudoers with `ALL=NOPASSWD: /usr/sbin/nginx -s reload` and `ALL=NOPASSWD:SETENV: /home/username/.local/share/letsencrypt/bin/letsencrypt` (with your username instead of `username`)
7. `(crontab -l 2>/dev/null; echo "5 10,20 * * * /path/to/redbmk/bin/update-certs")| crontab -`

### Add websites

1. `mkdir -p ~/websites/example.com/subdomain`
2. `ln -s /path/to/awesome/website ~/websites/example.com/subdomain/root`
3. Put custom nginx directives in `~/websites/example.com/subdomain/directives.nginx.conf`?
4. `/path/to/redbmk/bin/update-certs`
5. Repeat steps 1-4 as often as you like with different domains and subdomains
6. ????
7. PROFIT

# Let's Encrypt!

Now that Let's Encrypt has been available for a while, I've finally gotten around to installing and automating certificates.

There are plenty of other blog posts lately out on the interwebs about how to set this up, but I thought I'd share my experience as it may be somewhat unique and help a different subset of people. I have a few websites running on the same server, and want to have separate certificates for each one.

The most helpful post for me was [here on CodeTuts](https://codetuts.tech/free-ssl-certificate-letsencrypt-nginx/). They cover the basics for setting up and rewnewing a single website, so I'll skim over those details and just focus on what was unique to my situation.

If you're not using nginx and/or you only care about setting up a single website, you probably won't find this all that useful and should check out the CodeTuts tutorial.

### Basic (insecure) setup

I own multiple domains and wanted a simple way to spin up a new subdomain when working on some new project.

Personally I use nginx since it's flexible and easy to work with. I keep a `.nginx.conf` file in source control under my home directory and then symlink it so nginx knows where to find it.

```shell
sudo ln -s /home/zero_cool/.nginx.conf /etc/nginx/conf.d/zero_cool.conf
```

Inside my config I have this basic setup for insecure websites

```nginx
server {
  listen 80;
  listen [::]:80;

  server_name ~^(?<subdomain>[\w-]+)?\.?(?<domain>mydomain\.com|myotherdomain\.net|whydoihavesomanydomains\.io)$;

  resolver 8.8.8.8 8.8.4.4 valid=300s;
  resolver_timeout 5s;

  access_log /home/zero_cool/access.log;
  error_log /home/zero_cool/error.log;

  if ($subdomain = "") {
    set $subdomain www;
  }

  root /home/zero_cool/websites/$domain/$subdomain/root;

  index index.html index.htm;

  location / {
    try_files $uri $uri/ /200.html /404.html =404;
  }
}
```

Now, say I've been working on some static site and want nginx to start serving it. All I have to do is create a symlink.

```shell
mkdir -p ~/websites/example.com/www
ln -s ~/code/www/dist ~/websites/example.com/www/root

mkdir -p ~/websites/example.com/other-site
ln -s ~/code/other-site ~/websites/example.com/other-site/root
```

### Getting all set up

Let's Encrypt has [a getting started](https://letsencrypt.org/getting-started/) page that will walk you through getting set up. The first big hurdle will be installing [certbot](https://certbot.eff.org/) (or something similar) which will manage the certificates. If you're on a newer Debian system (like the latest Ubuntu) you can probably just run `sudo apt-get install letsencrypt`, but it will really just depend on your server.

For me, I pretty much followed the CodeTuts example linked above and simply cloned the git repo (note the repo has moved from letsencrypt/letsencrypt to [certbot/certbot](https://github.com/certbot/certbot)) and the `letsencrypt-auto` script is now `certbot-auto`.

```shell
sudo git clone git@github.com:certbot/certbot /opt/certbot
```

We also need a place for Let's Encrypt to verify that you own the domain. The certbot script will insert a file where you tell it and then Let's Encrypt's servers will try to read it from the `/.well-known/` location in your domain.

#### create the directory
```shell
sudo mkdir -p /var/www/.well-known
```

#### modify the existing config
```nginx
server {
  # ...

  location ~ /.well-known {
    allow all;
    root /var/www/;
  }

  # location /
  # ...
}
```

#### reload nginx
```shell
sudo nginx -s reload
```

We can also generate a Diffie-Helman group for added security, which can be used on each domain (we'll add it to the nginx config later).

```shell
sudo mkdir -p /etc/sslcerts
sudo openssl dhparam -out /etc/sslcerts/dhparam.pem 2048
```

### Let's Encrypt! (the fun part)

With Let's Encrypt, it's possible to have up to 100 subdomains on the same certificate. However, maybe I just like to complicate things, but I don't like the idea of someone inspecting a certificate for a website and seeing a list of all the subdomains I'm using or have used in the past.

I wrote a simple bash script to find all my domains and subdomains, and generate certificates using `certbot-auto`.

#### ~/bin/update-certs *(0755)*
```bash
#!/bin/bash

base_dir=${BASE_DIR:-~/secure-websites};

for D in $base_dir/*/*; do
  if [ -d "$D" ]; then
    domain=$(basename $(dirname "$D"))
    subdomain=$(basename "$D")

    certbot_cmd="/opt/certbot/certbot-auto certonly -n -q --dry-run"
    certbot_cmd="$certbot_cmd -a webroot --webroot-path=/var/www"
    certbot_cmd="$certbot_cmd -d $subdomain.$domain"

    if [ "www" = "$subdomain" ]; then
      # this will give us a cert with both www.example.com and example.com
      # since some people still type www. in front of urls
      certbot_cmd="$certbot_cmd -d $domain"
    fi

    $certbot_cmd;
  fi
done
```

The first time you run this it'll install some packages to a local folder and give you some feedback. The script will also update itself on subsequent runs if it detects that it's out of date, and you'll see similar output. After that you should see something like this, which is also the only output you'll get if everything is installed and up to date:

```shell
$ ~/bin/update-certs
Requesting root privileges to run certbot...
  /home/zero_cool/.local/share/letsencrypt/bin/letsencrypt certonly -n -q --dry-run -a webroot --webroot-path=/var/www -d other-site.example.com

Requesting root privileges to run certbot...
  /home/zero_cool/.local/share/letsencrypt/bin/letsencrypt certonly -n -q --dry-run -a webroot --webroot-path=/var/www -d www.example.com -d example.com
```

If all that looks good, just remove `--dry-run` from the script and run it again.

The part that makes this a little tricky is that the nginx directives `ssl_certificate` and `ssl_certificate_key` don't allow for variables, so you can't simply use the `$subdomain` and `$domain` variables to specify where to read the cert. Instead, each certificate needs its own server block! Luckily, we already have a script that goes through each directory so we can just use placeholders and replace them later.

There is a lot of boilerplate that goes into the SSH config. I would recommend doing a little more research on this so you understand all the directives, but here is basically what I'm using. **Note that the `Strict-Transport-Security` header is good practice but will cause you some headache if you want to turn off SSL for some reason. If you're not quite sure you're ready to make the switch or want to do some more testing first, probably comment that line out for now**.


#### ~/bin/.template.nginx.conf
```nginx
server {
  listen 80;
  listen [::]:80;

  server_name SUBDOMAIN.DOMAIN;

  return 302 https://$server_name$request_uri;
}

server {
  listen 443 ssl http2;
  listen [::]:443 ssl http2;

  server_name SUBDOMAIN.DOMAIN;

  ssl_certificate /etc/letsencrypt/live/SUBDOMAIN.DOMAIN/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/SUBDOMAIN.DOMAIN/privkey.pem;
  ssl_dhparam /etc/ssl/certs/dhparam.pem;

  ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
  ssl_prefer_server_ciphers on;
  ssl_ciphers "EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH";
  ssl_ecdh_curve secp384r1;
  ssl_session_cache shared:SSL:10m;
  ssl_session_tickets off;
  ssl_stapling on;
  ssl_stapling_verify on;
  resolver 8.8.8.8 8.8.4.4 valid=300s;
  resolver_timeout 5s;
  add_header Strict-Transport-Security "max-age=63072000";

  access_log ACCESS_LOG;
  error_log ERROR_LOG;

  root BASE_DIR/DOMAIN/SUBDOMAIN/root;

  location ~ /.well-known {
    allow all;
    root /var/www/;
  }

  index index.html index.htm;

  location / {
    try_files $uri $uri/ /200.html /404.html =404;
  }
}
```

I added the new ssh config as a template file with some placeholders. The bash script will then use it to generate a config in the `~/secure-websites` directory for each domain.

#### ~/bin/update-certs *(0755)*
```bash
#!/bin/bash

base_dir=${BASE_DIR:-~/secure-websites};
access_log=${ACCESS_LOG:-$base_dir/DOMAIN/SUBDOMAIN.access.log}
error_log=${ERROR_LOG:-$base_dir/DOMAIN/SUBDOMAIN.error.log}
nginx_template=${NGINX_TEMPLATE:-${BASH_SOURCE%/*}/.template.nginx.conf}

# inside the inner, subdomain for-loop, before the check for "www",
# we add this to replace placeholders with actual values

    config=$(cat "$nginx_template" | \
      sed -e "s#ACCESS_LOG#$access_log#g" \
          -e "s#ERROR_LOG#$error_log#g" \
          -e "s#BASE_DIR#$base_dir#g" \
          -e "s#SUBDOMAIN#$subdomain#g" \
          -e "s#DOMAIN#$domain#g" \
    );

# and inside the if-clause for "www", we add this:

      # This will replace "server_name www.example.com;" with "server_name example.com www.example.com;"
      # That way when you have a www domain you will also be listening on the root with the same domain
      config=$(echo "$config" | sed -e "s/server_name /server_name $domain /g");

      # And this part replaces /etc/letsencrypt/live/www.example.com/fullchain.pem
      # with /etc/letsencrypt/live/example.com/fullchain.pem, as that will be the default cert name
      config=$(echo "$config" | sed -e "s#live/www.#live/#g");

# last but not least, we need to output the config
# this should happen after the $certbot_cmd call happens, because
# if this is the first time calling it, the certs won't exist, so it
# will fallback to our default insecure website config

    echo "$config" > "$base_dir/$domain/.$subdomain.nginx.conf";

# laster but not leaster, at the very end of the script, after all the loops
# we need to reload the nginx config for changes to take effect

sudo nginx -s reload;
```

You'll also need to update the original nginx config to make it look in your `secure-websites` directory. That will make it easier when running your cert updater script. The hard-coded configs will override this default one because they use the exact domain and subdomain instead of a regex, [which takes precedence](https://nginx.org/en/docs/http/server_names.html).

#### ~/.nginx.conf
```nginx
  #replace the "root ..." line with this:
  set $website_root /home/zero_cool/websites;
  if (-d /home/zero_cool/secure-websites/$domain/$subdomain) {
    set $website_root /home/zero_cool/secure-websites;
  }

  root $website_root/$domain/$subdomain/root;

# after the server config make sure to include your new configs
include /home/zero_cool/websites/*/*/nginx.conf;
```

Finally, just run the script anytime you add or remove a site. Adding a cron will also ensure you keep your certs and nginx configs up to date. When [installing certbot](https://certbot.eff.org) they recommend running a cron twice daily at random minutes (so everybody isn't updating at the same time):

> Note:
> if you're setting up a cron or systemd job, we recommend running it twice per day (it won't do anything until your certificates are due for renewal or revoked, but running it regularly would give your site a chance of staying online in case a Let's Encrypt-initiated revocation happened for some reason). Please select a random minute within the hour for your renewal tasks.

To do this just run `crontab -e` and add the following line, replacing MINUTE with something random (between 0 and 59), and HOUR1 and HOUR2 with times that make sense for you. You may not want to run the script during your  sites' peak hours since it will reload the nginx config which may cause a (very) brief outage.

#### crontab
```
MINUTE HOUR1,HOUR2 * * * ~/bin/update-certs
```

You'll also need to have sudo permissions for a couple commands. To do this without prompting for a password, you can add the following lines to sudoers or a file in /etc/sudoers.d. [See here for more information](http://askubuntu.com/a/159009/23482).

#### /etc/sudoers.d/letsencrypt *(0444)*
```
zero_cool ALL=NOPASSWD: /usr/sbin/nginx -s reload
zero_cool ALL=NOPASSWD:SETENV: /home/zero_cool/.local/share/letsencrypt/bin/letsencrypt
```

### Let's get weird

OK, so that's great for static sites, maybe using an external API somewhere. What if I want to run some php on one of my subdomains? What about node? It's not really likely that I can have one config that knows what to do for any given file. Sure, I can have a `location ~ \.php$` directive, but then I would expect one server to run all my php files? What about a server that doesn't really care about the file extension and just routes based on the URL?

It took a bit of trial and error, and with hindsight being 20-20 and all it's obvious you can't just source configs using `$domain` and `$subdomain` variables since nginx doesn't load configs on the fly. Also, you can't have duplicate locations - so by adding a simple `include /home/zero_cool/secure-websites/DOMAIN/SUBDOMAIN/directives.conf` I wouldn't be able to do something like override the `location /` directive.

With all that in mind, a small tweak to the script allows us to override the `location /` directive or add on to the rest of the config.

The `include` in the config will basically just be ignored if that file doesn't exist. However, if you want to add some special rules to a website, that would be the place to do it. For example, say you want to send traffic to a php server, or you want to turn on autoindexing, you can create a `directives.conf` file in the subdomain's directory (which could be symlinked to something in source control) with something like this:

#### ~/secure-websites/example.com/wordpress/directives.conf
```nginx
index index.php index.html index.htm;

location / {
  try_files $uri $uri/ /index.php?q=$uri&$args;
}

location /public {
  autoindex on;
}

location ~.php {
  try_files $uri =404;
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  fastcgi_pass unix:/var/run/php5-fpm.sock;
  fastcgi_index index.php;
  include fastcgi_params;
}
```

To make this work, first lets remove the `location /` directive and replace it with another placeholder.

#### ~/bin/update-certs *(0755)*
```bash
# add the variable pointing to the default directive 
default_directives_template=${DIRECTIVES_TEMPLATE:-${BASH_SOURCE%/*}/.template.directives.conf};

    # inside the inner for-loop, before the set of placeholder replacements
    directives_template="#base_dir/$domain/.$subdomain.directives.conf";
    [[ -f "$directives_template" ]] || directives_template="$default_directives_template"

    # this gets the text and adds backslashes in front of newlines and hashes so sed can process it
    # it also adds indentation to make it look prettier
    # there's a link below that explains the weird sed variables
    directives=$(cat "$directives_template" | sed -e ':a;N;$!ba;s/\n/\\\n  /g' -e 's/#/\\#/g');

          # add after: -e "s#DOMAIN#$domain#g" \
          -e "s#DIRECTIVES#$directives#g" \
```

The weird `sed` variables in the script are are explained [here](https://stackoverflow.com/a/1252191/817950).

#### ~/.template.directives.conf
```nginx
index index.html index.htm;

location / {
  try_files $uri $uri/ /200.html /404.html =404;
}
```

#### ~/.nginx.conf
```nginx
  # replace index and location that was moved into the template with the following
  DIRECTIVES
```

### Full code

Undoubtedly there will be a few differences to your setup, so you might need to make some tweaks here and there. Hopefully the script is flexible enough for most situations. The code is [on github](https://github.com/redbmk/bin), and I'll try to keep this up to date with any changes made there. If you find any bugs or have any enhancements or fixes for it, please create an [issue](https://github.com/redbmk/bin/issues) or send a [pull request](https://github.com/redbmk/bin/pulls).

* [main script](https://github.com/redbmk/bin/blob/master/update-certs)
* [secure website nginx template](https://github.com/redbmk/bin/blob/master/.template.nginx.conf)
* [secure website directives template](https://github.com/redbmk/bin/blob/master/.template.directives.nginx.conf)
* [sample main nginx configuration](https://github.com/redbmk/bin/blob/master/.sample.nginx.conf)
