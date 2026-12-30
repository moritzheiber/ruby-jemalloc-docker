# Ruby Docker image, built with `jemalloc`

A Docker image for Ruby, built with [`jemalloc`](https://scalingo.com/blog/improve-ruby-application-memory-jemalloc).

The images are based on [the official Ruby "slim"](https://hub.docker.com/_/ruby) and [official Ubuntu "22.04"/"24.04"/"26.04" (LTS) images](https://hub.docker.com/_/ubuntu) on Docker Hub.

The following images are used:

- `ruby:${RUBY_VERSION}-slim`
- `ubuntu:22.04`
- `ubuntu:24.04`
- `ubuntu:26.04`

The following platforms are built:

- `linux/amd64`
- `linux/arm64`


The following Ruby versions are built:

- `3.2.11`
- `3.3.14`
- `3.4.13`
- `4.0.10`
- `4.1.0`

Images for Ruby >= 3.2.x are compiled with [YJIT](https://github.com/ruby/ruby/blob/master/doc/yjit/yjit.md) support.

Container images are available but no longer maintained for the following versions:

- `3.2.4`
- `3.2.5`
- `3.2.6`
- `3.2.7`
- `3.2.8`
- `3.3.4`
- `3.3.5`
- `3.3.6`
- `3.3.7`
- `3.3.8`
- `3.3.11`
- `3.4.1`
- `3.4.2`
- `3.4.3`
- `3.4.4`
- `3.4.10`
- `4.0.5`

and the following platforms:

- `ubuntu-20.04`

## Support for newer Ruby versions

GitHub Actions is set up to gather the latest available Ruby versions with the [ruby-versions-action](https://github.com/moritzheiber/ruby-versions-action) and feed it to the build process. The plan is to run the build pipeline and update the REAMDE from a template regularly (e.g. weekly) in the future. For now this has to be done manually, so feel free to open a new issue once a new release needs to be supported (it usually takes a few minutes to trigger the pipeline and update the README).

## Compiling your own image

The `Dockerfile` is set up in a way which makes it possible to compile pretty much any recent Ruby release [from the index on the ruby-lang.org website](https://cache.ruby-lang.org/pub/ruby/index.txt). The only two build arguments you need to provide are `RUBY_VERSION` (e.g. `4.1.0`) and the associated `sha256` checksum as `RUBY_CHECKSUM` (e.g. `26d71377347b7d8c608b562684ebdcd052737586da1b0891c4766ec65a6be2d3`) of the `tar.gz` package associated with the relevant version.

You can always use the [ruby-version-checker](https://github.com/moritzheiber/ruby-version-checker-rs) container to fetch the latest available Ruby releases and their corresponding checksums:

```console
$ docker run ghcr.io/moritzheiber/ruby-version-checker
# [...]
[
  {
    "name": "3.2.11",
    "url": "https://cache.ruby-lang.org/pub/ruby/3.2/ruby-3.2.11.tar.gz",
    "sha256": "b3eeabd6636f334531db3ffdc3229eb05e524740e6c84fdc043720573cf2f8b2"
  },
  {
    "name": "3.3.14",
    "url": "https://cache.ruby-lang.org/pub/ruby/3.3/ruby-3.3.14.tar.gz",
    "sha256": "d0438ee291b0cacaf97c7a71df4c939d7f3265c8c2d1b8ffe27311f71fc680b0"
  },
  {
    "name": "3.4.13",
    "url": "https://cache.ruby-lang.org/pub/ruby/3.4/ruby-3.4.13.tar.gz",
    "sha256": "d0d3bf3dd8c224a3c3b7ecd816a0f1b2cbcf4f87b5afcbdbe91d3fef177f351a"
  },
  {
    "name": "4.0.10",
    "url": "https://cache.ruby-lang.org/pub/ruby/4.0/ruby-4.0.10.tar.gz",
    "sha256": "b53eef3371fa5d3e3b74340edcd015f06d5d8853968d4e539a5264fce41ed9f1"
  },
  {
    "name": "4.1.0",
    "url": "https://cache.ruby-lang.org/pub/ruby/4.1/ruby-4.1.0.tar.gz",
    "sha256": "26d71377347b7d8c608b562684ebdcd052737586da1b0891c4766ec65a6be2d3"
  }
]
```


If you wish to pass additional compile-time options you can use the build argument `ADDITIONAL_FLAGS` (e.g. to enable YJIT support for Ruby >= `3.2.x`):

```console
$ docker build \
  --build-arg RUBY_VERSION="4.1.0" \
  --build-arg RUBY_CHECKSUM="26d71377347b7d8c608b562684ebdcd052737586da1b0891c4766ec65a6be2d3" \
  --build-arg ADDITIONAL_FLAGS="--enable-yjit" \
  -t ruby-jemalloc:4.1.0-slim .
```
The `Dockerfile` uses [the official Ruby `slim` image](https://hub.docker.com/_/ruby) by default, but you can also use your own base image by passing the build argument `IMAGE_NAME`:

```console
$ docker build \
  --build-arg RUBY_VERSION=4.1.0 \
  --build-arg RUBY_CHECKSUM=26d71377347b7d8c608b562684ebdcd052737586da1b0891c4766ec65a6be2d3 \
  --build-arg IMAGE_NAME=ubuntu:22.04 \
  -t ruby-jemalloc:4.1.0-ubuntu-22.04 .
```
_Note: Ruby `4.1.0-slim` is the default when building the Docker image without any build arguments._

## Tests

The tests are run using [`goss`](https://github.com/aelsabbahy/goss):

```console
dgoss run -ti ruby-jemalloc
```

You can specify the Ruby version to test for by passing `RUBY_VERSION` as a variable:

```console
dgoss run -ti -e RUBY_VERSION=4.1.0 ruby-jemalloc
```

_Note: `4.1.0` is the default. And don't forget to also pass the correct `RUBY_CHECKSUM`._
