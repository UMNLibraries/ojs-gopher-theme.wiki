Creating a release of the gopher theme involves two things: 
1) Creating a release in the [OJS Gopher Theme](https://github.com/UMNLibraries/ojs-gopher-theme) repository. This is accomplished under Releases -> Draft a new release. Just use the main branch for the release. The other important piece is the downloadable tarball. You need to add a downloadable tar.gz file under Assets. Follow the directions below to create the file. 
2) Updating the plugins.xml file in the [Plugin Gallery](https://github.com/johnbarneson/plugin-gallery) repository. This is a fork of the main plugins.xml file at PKP that tracks the entire plugin gallery for PKP software. You create a pull request from the forked repo against the main repo and your release information is updated to the XML file.

# Creating a release for the PKP Gallery
## From Your Local Copy of this Repository
1. Commit your local changes and push to [ojs-gopher-theme](git@github.com:UMNLibraries/ojs-gopher-theme.git)
2. Copy the ojs-gopher-theme directory and rename it gopher. `cp -r ojs-gopher-theme/ gopher/`
3. Create a zipped tar file of the above gopher directory and incorporate the release version, e.g. `gtar -czv -f gopher-1_0_2-0.tar.gz gopher/`
4. Get a MD5 checksum of the above tar.gz file for inclusion in the plugins.xml file. `md5 gopher-1_0_2-0.tar.gz`

## From the Plugin Gallery Repository
[Fork of the Plugin Gallery](https://github.com/johnbarneson/plugin-gallery/tree/main)