[Podman secrets](https://docs.podman.io/en/v4.6.0/markdown/options/secret.html) can be used to store the database password securely instead of exposing it in plain text within the container files. To use them, simply replace the `Environment` directive containing the database password with the respective `Secret` directive in `immich-database.container`:

```diff
- Environment=POSTGRES_PASSWORD=${DB_PASSWORD}
+ Secret=immich_db_password,type=env,target=POSTGRES_PASSWORD
```

And in `immich-server.container`:

```diff
- Environment=DB_PASSWORD=${DB_PASSWORD}
+ Secret=immich_db_password,type=env,target=DB_PASSWORD
```

The secret can be created securely in the terminal using the following command:

```shell
systemd-ask-password -n "Enter Immich DB Password:" | podman secret create immich_db_password -
```

Here are some resources for Podman secrets that you might find useful:

- [Using Secrets with Enviroments in Quadlets](https://www.reddit.com/r/podman/comments/1lp1vfr/using_secrets_with_enviroments_in_quadlets/)
- [Podman secrets - How the hell does it work?](https://www.reddit.com/r/podman/comments/16onu8p/podman_secrets_how_the_hell_does_it_work/)