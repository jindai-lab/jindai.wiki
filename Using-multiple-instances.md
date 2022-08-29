Jindai is runnable as a standalone service, where a single machine conducts all roles including file storage, backend database, data processing, and user interface. However, it is extensible in that one may run multiple instances on different machines for roles.

A typical deployment structure is composed of following three major instances:

- File Storage, running with `python3 -m jindai -c config.yaml storage-serve --port ${STORAGE_PORT}`.
- User Interface, running `jindai-ui` or serving static files compiled from `jindai-ui`.
- Data Processing, running with `python3 -m jindai -c config.yaml web-service`.

With a standalone MongoDB instance, running in a Docker container.

There can be multiple file storage instances with the help of a reverse proxy, Nginx for example (see below for example configuration). Create several empty directories on your major (failing back) file storage instance, mapping accesses to them to respective instances, and you may easily extend your storage with least efforts. To be sure, you can always mount SMB/NFS through OS functionalities, but when it is difficult to handle with permission problems (as in LXC containers), running multiple storage instances can help.

## Nginx example for reverse proxifing

```nginx
server {
        listen 80;
        server_name storage.localhost;
        allow 127.0.0.1; deny all;

        location / {
                proxy_pass http://localhost:8371;  # this is our failing back storage instance
                include proxy_params;
        }

        location /file/dir_a { # note: if `dir_a` is not on `/` of `server-1`, you should also reverse proxify `/file/absolute/path/to/dir_a` to `server-1`.
                proxy_pass http://server-1:8371;
                include proxy_params;
        }

        location /file/dir_b {
                proxy_pass http://server-2:8371;
                include proxy_params;
        }

        location /file/dir_c {
                proxy_pass http://server-3:8371;
                include proxy_params;
        }
}

server {
        listen 80;
        server_name ~^(img-.*\.)?jindai.localhost; # note: this is a must if you have `multiple_image_domains` enabled in `src/api.js` of `jindai-ui`.
        root /var/www/jindai-ui/dist/;

        location / {
                try_files $uri $uri/ /index.html =404;
        }

        location /api {
                proxy_pass http://localhost:8370; # local data processing instance
                include proxy_params;
        }

        location /images/ {
                rewrite /images/(.*) /$1 break;
                proxy_pass http://storage.localhost;
                include proxy_params;
        }
}
```

Correspondingly, set `storage_proxy: http://storage.localhost/` in your `config.yaml` file.