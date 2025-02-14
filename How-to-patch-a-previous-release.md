**When it becomes necessary:** If a user reports a bug or issue of an older release version and the latest release has breaking changes that the user can't integrate at the moment.

1) Checkout the tag the user requests a patch for (e.g. v2.12.1):  
`git checkout v2.12.1`

2) Create a new branch to exit [detached head mode](https://git-scm.com/docs/git-checkout#_detached_head):  
`git switch -c new-branch-name`

3) Commit your changes 

4) Create a new tag:  
`git tag v2.12.2`  
Make sure the tag doesn't already exist.

5) Change the version number in `package.json' to match the new tag.

6) Push the changes.

7) Delete `package-lock.json` and run:  
`npm install`  
`npm run build`  
`npm run build:plainJS`  

8) Publish the package:  
`npm publish`  

9) Create a new release at https://github.com/ts4nfdi/terminology-service-suite/releases
    * Click "Draft a new release"
    * Choose the tag and branch you created
    * Uncheck the box "Set as the latest release"
    * For the title and description, take a look at the other releases

10) Incorporate the changes into the main branch, since this isn't automatically done.