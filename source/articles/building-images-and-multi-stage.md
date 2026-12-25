# Building images, build context and multi-stage builds

**Covers:** docker build, build context, .dockerignore, node_modules, multi-stage build, cache, stage, caches, stages, --from, --target, multi-stage builds

## From recipe to image {#overview}
Once you have a Dockerfile, a single command turns it into an image. Many people miss two things about it: what Docker actually sends in order to build, and how to avoid shipping your build tools to production. In this article we go through the command, the folder that travels with it, and a technique that makes the final image small.

## docker build {#docker-build}
`docker build` reads a Dockerfile and turns its instructions into an image. A typical call is `docker build -t myapp:1.0 .`. The `-t` flag names, or tags, the result. The final `.` is the location of the build context, which here is the current folder.

Docker prints each step as it runs, and it marks the steps it took from the cache. At the end, you have an image that you can run or push. If the Dockerfile has another name, point to it with `-f`, such as `docker build -f Dockerfile.dev .`.

## build context {#build-context}
The build context is the set of files in the folder you pass to `docker build`. Instructions such as COPY can take files only from there. The builder transfers the files it needs, so a broad instruction such as `COPY . .` pulls in everything in the folder.

That makes a large folder a problem. If your project contains a 2 GB data folder or a `node_modules` directory, a `COPY . .` sends all of it to the builder, which is slow. It can also leak files into the image by accident. A `.dockerignore` file fixes this, as the next section shows.

## .dockerignore {#dockerignore}
A file named `.dockerignore` in the project root lists patterns for the build to leave out, one per line, in the same way that `.gitignore` does for Git. Typical entries are `.git`, `node_modules`, `*.log` and files with secrets. Leaving them out keeps the upload small and keeps secrets out of the image. Use one in every project.

## node_modules {#node-modules}
`node_modules` is the folder where a Node.js project keeps its installed packages. It is large, and `npm install` can rebuild it inside the image, so it is normally listed in `.dockerignore`. Copying your own copy in is also risky, because packages built for another operating system may not work in the image.

## multi-stage build {#multi-stage-build}
A multi-stage build is a Dockerfile technique with two or more stages. One stage compiles or builds the application, with all its heavy build tools, and then you copy only the finished result into a clean, small final stage. Docker throws the first stage away, and only the last one becomes the image you ship.

This matters because the tools needed to build, such as compilers, package managers and test frameworks, are not needed to run. If you leave them in, the image is larger, downloads are slower and attackers have more to use. Each stage starts with its own FROM, and you copy between stages with `COPY --from=<stage>`.

## Cache {#cache}
When one step changes, it and the steps after it are built again. Put things that rarely change, such as installing dependencies, before things that change often, such as your source code.

## Stage {#stage}
Each stage can use a different base image. A later stage copies only the files it needs from an earlier one, so compilers and other build tools stay out of the final image.

## --from {#from}
`COPY --from=build` takes files from the stage named `build`, not from your project folder.

## --target {#target}
`--target build` stops the build at that stage, which helps with debugging.

## A worked example {#example}
Here a small Go program is built in one stage and run in another.

```dockerfile
FROM golang:1.27 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app .

FROM alpine:3.25
COPY --from=build /out/app /usr/local/bin/app
CMD ["app"]
```

Let's see how it works.

1. The first stage starts from an image with the full Go toolchain and builds the program into `/out/app`. `CGO_ENABLED=0` makes a self-contained program that also runs on Alpine.
2. The second stage starts from a tiny Alpine image.
3. `COPY --from=build` takes only the compiled file from the first stage.
4. The final image does not contain the compiler or the source code.

Now compare the sizes. The Go image is about 850 MB, and a single-stage build that ships it would be about 850 MB plus the program. The Alpine image is about 8 MB, and the compiled program is perhaps 10 MB. The multi-stage result is roughly 18 MB, which is about 2 percent of the other size. It downloads in a moment and has far fewer files to attack.

Build it with `docker build -t shop:2.0 .`, run from the folder that holds the Dockerfile. If that folder also held a 1.5 GB `data` directory, `COPY . .` would send all of it, taking perhaps a minute before the first step even starts. A `.dockerignore` with the line `data` brings that back to a fraction of a second.

You can also stop at an earlier stage, for debugging, with `--target build`.

## A common mistake {#mistake}
A common slip is to run `docker build` in a large folder with no `.dockerignore`. The build is slow and may copy secrets into the image. A second slip is to use a single stage, so the final image carries the compiler. Use multi-stage for any language with a separate build step.

## Key points {#key-points}
- `docker build -t name:tag .` builds an image from the Dockerfile in the build context.
- The build context is the folder you pass to the build, so keep it small with `.dockerignore`.
- A multi-stage build compiles in one stage and ships only the result from another.
- The result is a much smaller, safer final image.
