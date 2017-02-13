Use the following to redirect all HTTP traffic for all VIRTUAL_HOST to HTTPS:

```sh
RUN mkdir /etc/nginx/vhost.d
RUN { \
      echo "if (\$proxy_x_forwarded_proto = 'http') {"; \
      echo "  return 301 https://\$host\$request_uri;"; \
      echo '}'; \
    } > /etc/nginx/vhost.d/default_location
```

Note: You may have heard that [if is evil](https://www.nginx.com/resources/wiki/start/topics/depth/ifisevil/) due to performance concerns, but if you read that page by the author's of Nginx, you will find that using a `return` like the above is a perfectly acceptable usage.