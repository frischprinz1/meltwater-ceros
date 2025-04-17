Deply to specific project
npx wrangler pages deploy <BUILD_OUTPUT_DIRECTORY> --project-name=<PROJECT_NAME>


 npx wrangler pages deploy ./experience-social-media-calendar-2025 --project-name=social-media-calendar-2025

 To deploy to remote,
 
 authenticate wrangler to cloudflare:
 `npx wrangler login`
 then deploy with:
 `npx wrangler pages deploy . --project-name=meltwater-experience`

There's also an alias `wd` that you can use instead of `npx wrangler pages deploy`. 