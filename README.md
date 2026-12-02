# Rehosted Ceros assets

This is a self-hosted version of Ceros assets. They are HTML pages that includes all the necessary CSS and JavaScript files for Ceros experiences.

## To deploy to remote,
 
Authenticate wrangler to Cloudflare:

`npx wrangler login`

then deploy with:

`npx wrangler pages deploy . --project-name=meltwater-ceros-new`

There's also an alias `wd` that you can use instead of `npx wrangler pages deploy`


## Reference
To use wrangler to deploy to a specific project, the format looks like:

`npx wrangler pages deploy <BUILD_OUTPUT_DIRECTORY> --project-name=<PROJECT_NAME>`
