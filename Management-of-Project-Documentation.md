# Technical Wiki

Use this wiki for technical steps and details relevant to the development team.

# End-User Documentation
## Summary of Documentation Framework
End-user documentation is hosted at [nathanbollig.github.io/rt-quic-db/](nathanbollig.github.io/rt-quic-db/). This is rendered from the `/docs` subfolder of the repo. The website's `index.html` file resides in `/docs/_build/html/`, but GitHub only renders a file called `index.html` in the top level of the doc directory, which is set to `/docs` and cannot be any deeper. Therefore, there is a manually created file `/docs/index.html` which simply redirects to `/docs/_build/html/index.html` when rendered. As long as this file is not deleted, it does not need to be touched to update the documentation in the future.

## Updating Documentation
To update the documentation, you must follow these steps:
 1. Make the desired changes to the necessary `.rst` files in your local copy of the repo.
 2. Run a sphinx html build locally to update the contents of `/docs/_build`. In a terminal, navigate to `mgm/docs/` and execute the command `make html` in Linux/Mac OS or `.\make.bat html` in Windows PowerShell.
 3. Push all updates to GitHub, or submit a pull request.
 4. The commit will trigger an Action in GitHub to rebuild the docs webpage. After several minutes, the changes should take effect automatically.

## Documentation Conventions
Please attempt to adhere to the following conventions when updating end-user documentation.
1. Keep photos in `/docs/photos`. The name of each photo should start with the name of the rst file in which it is primarily used, e.g. `teamadmin_registration.png`.