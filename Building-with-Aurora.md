# Building with Aurora

## Cleaning the workspace

It might be a good idea to start any build process by cleaning the workspace:

> gradle clean


***


## A library for Bintray

> gradle bintrayUpload

automatically builds and uploads the library to Bintray - you just have to go to Bintray's website and confirm the publication.


***


## A standalone application

> gradle build

The executable packages will be in **build/distributions**

In particular, a MoonDeploy application requires these steps:

0. Commit the source files (there is, however, no need to push)

0. Run the above command line

0. Ensure the build was successful

0. Push to GitHub

0. Create a new release on GitHub, and append the following artifacts:

 * **build/App.moondeploy**

 * **build/distributions/(zip file)**

0. Publish the release on GitHub