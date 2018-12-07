# Gatsby Days (Contentful Demo)

## Demos

It's important to note that these demos are intentionally simplified. A more real-world application built with Contentful + Gatsby would take quite a bit longer to build and illustrate some of the differences between Gatsby Preview and Netlify, e.g. a site with thousands of pages.

### Pushing a change to Contentful

This will kick off a [netlify deploy][netlify] as well as a trigger of the Gatsby Preview webook, which will re-build the [preview][gatsby-preview].

This will illustrate the speed in which Gatsby Preview can re-build upon change, which is effectively instant. Netlify has to re-build the whole site on any change, because it doesn't have the necessary context about the build process nor content model.

### Pushing a change to Github

If a master push, both Gatsby Preview and Netlify will re-build.

If working in a branch, deploy previews for Netlify will be automatically generated (open a PR to see the comment, status).

For an example of a Netlify deploy preview, see [this PR](https://github.com/DSchau/contentful-example/pull/1)

## Something went wrong

Oh no! Probably an aberration, but if so, try some of the following:

- `kubectl get pods | grep gatsby-days | cut -d' ' -f1 | xargs kubectl logs $1 -f`
    - This will tail logs from the gatsby-days pod to your console
- `kubectl get pods | grep gatsby-days | cut -d' ' -f1 | xargs kubectl delete pod $1`
    - This will kill the pod, and restart another pod
    - Only use this as a final resort

## Links

- [Gatsby Days Preview][gatsby-preview]
- [Github][github]
- [Netlify][netlify]
- [Contentful][contentful]

[github]: https://github.com/DSchau/contentful-example
[contentful]: https://app.contentful.com/spaces/rtgk2rc43dxx/entries?id=mn3qaA8BmvNf7fEj&contentTypeHidden=false&order.fieldId=updatedAt&order.direction=descending&displayedFieldIds=updatedAt&displayedFieldIds=author
[netlify]: https://app.netlify.com/sites/gatsby-days-demo/deploys
[gatsby-preview]: https://gatsby-days-demo-preview.gtsb.io/
