# Curiosity Report: Docker Registries

## Introduction
In a typical DevOps workflow, Docker images are built, published to a registry, and pulled by the environment where the application will run. Some organizations choose to use established registry services like Docker Hub or Amazon ECR, while others choose to host their own registries internally. 

I have dived deeper into this topic over the past couple of weeks to better understand why registries are important and what it takes to self-host one. At my currrent job, we use a several open-source applications that run in Docker containers. One of the containers has not had a specific version tagged in a number of years but a new version of the container is pushed to Docker Hub every day under the latest tag. 

Since it is generally best practice to pin image versions rather than rely on the latest tag, we have been talking about self-hosting our own registry. This would allow us to pull down the latest version from Docker Hub, assign it an internal version tag and then push it to our registry to presevere the specific version that we are using. We could also record its digest to ensure that deployments retreive the exact content that was tested.

This is relevant to QA and DevOps because an image that passes testing should be the same image deployed to production. If a mutable tag changes between testing and deployment, we could unintentionally deploy an untested version. I wanted to find out how difficult it would be to operate our own registry and whether it could help address this problem. 

## Background Research
A registry is a service that stores and distributes container images. A repository is a named collection of related images within a registry, and a tag is a human-readable reference to a particular images. For example, in `localhost:5000/demo:v1`, `localhost:5000` identifies the registry, demo identifies the repository and `v1` is the tag. 

Images consist of filesystem layers and metadata. An image manifest describes the configuration and layers, referencing them by content digests. An image index can reference multiple manifests, such as images for different architectures or associated attestations. Registries can reuse identical blobs instead of storing another copy for every image version. 

Unlike tags, which can be reassigned, digests identify specific content. Even a tag such as `v1` can be overwritten unless the registry enforces immutability. A digest reference avoids this ambiguity, provided the referenced content remains available in the registry.

## Current State of the Art
There are several approaches to container image hosting. Some provide a minimal registry service, while others include broader artifact management and security capabilities. Below is a table with a couple of the more popular solutions with their hosting model and main advantage:

| Registry                  | Hosting model | Main advantage                                                                 |
|---------------------------|---------------|--------------------------------------------------------------------------------|
| Distribution              | Self-hosted   | Lightweight, configurable registry available as the official `registry` image  |
| Harbor                    | Self-hosted   | Role-based access control, vulnerability scanning integration, and replication |
| Docker Hub                | Managed       | Public image ecosystem and hosted repositories                                 |
| GitHub Container Registry | Managed       | Integration with GitHub repositories and workflows                             |
| Amazon ECR                | Managed       | Integration with AWS deployment and identity services                          |

Self-hosted registries are typically used to store proprietary images, preserve approved versions of third-party software, distribute images across private networks, and support CI/CD pipelines. In a typical workflow, a pipeline builds an image, publishes it to the registry, and makes it available to testing and deployment environments. By referencing an approved image and digest, teams can deploy the same image that passed QA without rebuilding it.

Distribution supports persistent storage, configurable storage backends, authentication, TLS encryption and an HTTP API. However, the administrator is responsible for configuring security, monitoring storage, applying updates, maintaining backups, and ensuring availability. If the registry goes offline, deployments that require pulling images may fail. The basic registry also lacks a built-in graphical management interface and vulnerability scanning. More advanced platforms such as Harbor provide additional capabilities. 

The main trade-off between self-hosting and managed solutions is that self-hosting provides greater control over image storage and distribution but transfers operational responsibilities to the organization. For the problem at my job, a basic registry could provide the image preservation functionality we need, but a production deployment would require additional security and maintenance planning. 

## Experiment: Hosting and Using My Own Distribution Registry
### Objective
The goal of this experiment was to determine whether I could host my own Docker registry, publish a custom image, inspect its stored metadata, and retrieve the same image after removing its local reference. I expected the registry to preserve the published image and return the same content when it was pulled again. 

### Step 1: Run the registry
``` bash
docker run -d --name curiosity-registry \
  -p 127.0.0.1:5000:5000 \
  -v curiosity-registry-data:/var/lib/registry \
  -e OTEL_TRACES_EXPORTER=none \
  registry:3
```

The port binding limits access to the local machine. The named volume stores registry data independently of the container. This setup uses an unauthenticated local development environment and is not suitable for production use.

Verify the registry is responding:
``` bash
curl -i http://localhost:5000/v2/
curl http://localhost:5000/v2/_catalog
```

The response should be something like:
```
HTTP/1.1 200 OK
Content-Length: 2
Content-Type: application/json
Docker-Distribution-Api-Version: registry/2.0
Date: Thu, 26 Nov 2026 17:52:01 GMT

{}{"repositories":[]}
```

### Step 2: Build a custom Docker image
In a new directory, create a file named `Dockerfile`: 
```
FROM alpine:3.24
COPY message.txt /message.txt
CMD ["cat", "/message.txt"]
```

Create `message.txt` in the same directory that contains:
`I love CS 329 at BYU!`

Build the image and record its ID:
```
docker build -t localhost:5000/demo:v1 .
docker image inspect --format '{{.Id}}' localhost:5000/demo:v1
docker run --rm localhost:5000/demo:v1
```

You should get an output like:
```
[+] Building 2.0s (7/7) FINISHED                           docker:desktop-linux
 => [internal] load build definition from Dockerfile                       0.1s
 => => transferring dockerfile: 112B                                       0.0s
 => [internal] load metadata for docker.io/library/alpine:3.24             1.5s
 => [internal] load .dockerignore                                          0.0s
 => => transferring context: 2B                                            0.0s
 => [internal] load build context                                          0.1s
 => => transferring context: 60B                                           0.0s
 => [1/2] FROM docker.io/library/alpine:3.24@sha256:f59abe656b692d901e184  0.1s
 => => resolve docker.io/library/alpine:3.24@sha256:f59abe656b692d901e184  0.0s
 => [2/2] COPY message.txt /message.txt                                    0.0s
 => exporting to image                                                     0.3s
 => => exporting layers                                                    0.1s
 => => exporting manifest sha256:81f908b1d6e78c4fa75402fa839bd6e6e7dcbc46  0.0s
 => => exporting config sha256:3f43ccc533468dfbb44771e4859bc4edf23ef2af90  0.0s
 => => exporting attestation manifest sha256:dfa6958e50052282e3ec65bb871e  0.0s
 => => exporting manifest list sha256:2d445c5af671cdd86143db75b39e9127e91  0.0s
 => => naming to localhost:5000/demo:v1                                    0.0s
 => => unpacking to localhost:5000/demo:v1                                 0.1s
sha256:2d445c5af671cdd86143db75b39e9127e91c91ded5181a155b60f036700c18a6
I love CS 329 at BYU!
```

The ID is the sha256 hash.

### Step 3: Push the image and inspect the registry
```
docker push localhost:5000/demo:v1
curl http://localhost:5000/v2/_catalog
curl http://localhost:5000/v2/demo/tags/list
```

You should get a similar output to:
```
The push refers to repository [localhost:5000/demo]
7fc8c41b0f2b: Pushed
af637e565a0d: Pushed
881fc932939e: Pushed
v1: digest: sha256:2d445c5af671cdd86143db75b39e9127e91c91ded5181a155b60f036700c18a6 size: 855
{"repositories":["demo"]}
{"name":"demo","tags":["v1"]}
```

The digest sha should be the same as the image ID from the previous step. 

Inspect the manifest or image index returned by the registry: 
```
curl -i \
  -H 'Accept: application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json, application/vnd.docker.distribution.manifest.v2+json, application/vnd.docker.distribution.manifest.list.v2+json' \
  http://localhost:5000/v2/demo/manifests/v1
```

The will tell you information about the image. The output should be similar to:
```
HTTP/1.1 200 OK
Content-Length: 855
Content-Type: application/vnd.oci.image.index.v1+json
Docker-Content-Digest: sha256:2d445c5af671cdd86143db75b39e9127e91c91ded5181a155b60f036700c18a6
Docker-Distribution-Api-Version: registry/2.0
Etag: "sha256:2d445c5af671cdd86143db75b39e9127e91c91ded5181a155b60f036700c18a6"
Date: Sat, 28 Nov 2026 17:12:06 GMT

{
  "schemaVersion": 2,
  "mediaType": "application/vnd.oci.image.index.v1+json",
  "manifests": [
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:81f908b1d6e78c4fa75402fa839bd6e6e7dcbc4600ddc16d2a4e19641d99d5b7",
      "size": 668,
      "platform": {
        "architecture": "amd64",
        "os": "linux"
      }
    },
    {
      "mediaType": "application/vnd.oci.image.manifest.v1+json",
      "digest": "sha256:dfa6958e50052282e3ec65bb871eba0a68930defd20b875646757044218208ce",
      "size": 566,
      "annotations": {
        "vnd.docker.reference.digest": "sha256:81f908b1d6e78c4fa75402fa839bd6e6e7dcbc4600ddc16d2a4e19641d99d5b7",
        "vnd.docker.reference.type": "attestation-manifest"
      },
      "platform": {
        "architecture": "unknown",
        "os": "unknown"
      }
    }
  ]
}
```

### Step 4: Remove the local image reference and pull it again
```
docker image rm localhost:5000/demo:v1
docker image ls localhost:5000/demo
docker pull localhost:5000/demo:v1
docker image inspect --format '{{.Id}}' localhost:5000/demo:v1
docker run --rm localhost:5000/demo:v1
```

The output should be similar to:
```
Untagged: localhost:5000/demo:v1
Deleted: sha256:2d445c5af671cdd86143db75b39e9127e91c91ded5181a155b60f036700c18a6
                                                            i Info →   U  In Use
IMAGE   ID             DISK USAGE   CONTENT SIZE   EXTRA
v1: Pulling from demo
af637e565a0d: Pull complete
7fc8c41b0f2b: Download complete
Digest: sha256:2d445c5af671cdd86143db75b39e9127e91c91ded5181a155b60f036700c18a6
Status: Downloaded newer image for localhost:5000/demo:v1
localhost:5000/demo:v1
sha256:2d445c5af671cdd86143db75b39e9127e91c91ded5181a155b60f036700c18a6
I love CS 329 at BYU!
```

The digest returned by the pull matches the digest returned by the push and the registry API. The container also prints the same message as before. Removing the local image reference does not guarantee that every cached layer has been removed, but the successful pull demonstrates that the registry can resolve and distribute the published image. 

## What I learned
This experiment showed me that hosting a basic Docker registry is relatively straightforward. Using the official registry container, I was able to publish and retrieve an image using the same Docker commands that are normally used with Docker Hub. The main difference was specifying my own registry address in the image tag. 

Inspecting the registry through its HTTP API also helped me understand what happens behind the scenes. The registry stores more than a human-readable image tag. In my experiment, the tag pointed to an OCI image index, which referenced the application manifest and an attestation manifest. The digest allowed me to verify that the content retrieved from the registry was the same content I had published.

The biggest takeaway for my job is that we could use an internal registry to preserve a known version of an open-source image even when the upstream projct only publishes a latest tag. We could pull the upstream image, assign an internal version, publish it to our registry, test the image, and record its registry digest for deployment. This would reduce the risk of unintentionally deploying a newer, untested version.

I also learned that self-hosting does not automatically solve every problem associated with container image management. Tags can still be overwritten, and the registry must be secured, maintained and backed up. My experiment used a local unauthenticated registry, so additional work would be necessary before adopting this approach at my job. 

Overall, this research gave me a better understanding of how registries fit into QA and DevOps workflows and how controlling images we distribute can improve deployment consistency. 

### References 
- [What is a container registry? - RedHat](https://www.redhat.com/en/topics/cloud-native-apps/what-is-a-container-registry)
- [What is a container registry? - IBM](https://www.ibm.com/think/topics/container-registry)
- [Distribution documentation](https://distribution.github.io/distribution/)
- [Deploy a registry server](https://distribution.github.io/distribution/about/deploying/)
- [Docker image tags](https://docs.docker.com/reference/cli/docker/image/tag/)
- [Harbor](https://goharbor.io/)
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Amazon ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Docker image digests](https://docs.docker.com/dhi/explore/security-concepts/digests/)
- [Choosing a Container Registry](https://shipyard.build/blog/container-registries/)