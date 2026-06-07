# Local SSL and virtual hosts

Devaron can turn folders in `www` into local sites with clean local domains.

## Virtual hosts

Instead of opening every project through `localhost/project-name`, Devaron can create local virtual hosts such as:

```text
my-project.local
client-api.local
wordpress-test.local
```

This makes local development closer to production-style hostnames and avoids path issues in frameworks and CMS projects.

## Local HTTPS

Devaron can also open local sites over HTTPS with local development certificates. Browsers may show a warning for local self-signed certificates. That is normal for local development.

## Framework detection

For projects that use public web roots, Devaron can route to the expected folder structure, such as:

- Laravel `public`
- Symfony `public`

