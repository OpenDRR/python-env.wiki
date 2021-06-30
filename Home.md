Welcome to the python-env wiki!

## How to build and log

```bash
docker build --no-cache --progress=plain -t atlfok/python-env . 2>&1 | tee /tmp/my-image.build.log
```