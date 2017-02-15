# How to troubleshoot?

Let's say the nginx-proxy container name is `nginxproxy`.

## Gather information

### Extract the log

    docker logs nginxproxy


### Extract the generated nginx configuration

    docker exec nginxproxy cat /etc/nginx/conf.d/default.conf


### Manually reload nginx

    docker exec nginxproxy nginx -s reload

This will eventually provide an useful error message that is not provided in the container log.