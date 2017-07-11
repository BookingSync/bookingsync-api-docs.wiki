When publishing a new update, you also need to create a new release to ensure subscribers get notified.

The releases subscription can be done using https://github.com/BookingSync/bookingsync-api-docs/releases.atom

Here's how to create a new release:

## 1) create a new tag with today as version number

```sh
git tag -a v20170711 -m "Version 2017-07-11"
git push --tags
```

## 2) create a new release following the doc from https://help.github.com/articles/creating-releases/
It's best to add the content of the changelog in the release description.