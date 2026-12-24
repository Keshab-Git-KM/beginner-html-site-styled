# beginner-html-site-styled

This is a basic one-page website with styling applied to help beginners learn the fundamentals of CSS ([run the example live](http://mdn.github.io/beginner-html-site-styled/)). You can build up this example by following our [CSS: Styling the content](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content) tutorial.

Also see our [CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics) module for more information on CSS basics.

Please DO NOT file issues on this repo or open pull requests to edit it, even to practice editing on GitHub. We need to keep this content synchronized with the corresponding tutorial. If you find a problem, open an issue about it on [MDN's content repository](https://github.com/mdn/content).
# Cloud DevOps Final Project

This repository is deployed through Jenkins to a Kubernetes cluster. The pipeline builds the Docker image, pushes it to Docker Hub, and applies the manifests in `k8s/`.

The application is deployed with five replicas and exposed through NodePort `30010`.
