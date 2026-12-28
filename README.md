# Mechler Assets

Static public asset repository for assets.mechler.co.

## Deploy

- GitHub repository: mrmechler/mechler-assets (private)
- Cloudflare Pages project: mechler-assets
- Production branch: main
- Framework preset: None
- Build command: exit 0
- Build output directory: public
- Custom domain: assets.mechler.co

Deploy the Pages project and associate the custom subdomain in the Pages dashboard before creating any necessary DNS CNAME. If Cloudflare already manages the mechler.co DNS zone, Cloudflare Pages can create the record in that zone. Otherwise use the Pages hostname shown in the dashboard as the CNAME target at the current DNS provider.

Documentation:
- https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- https://developers.cloudflare.com/pages/configuration/custom-domains/

## Layout

Only files in public/ are intended for public hosting.

- public/branding/ — approved logos, brand graphics and signatures
- public/headshots/ — approved headshot assets
- public/compliance/ — currently approved publicly available brokerage documents
- public/documents/ — public guides and downloads
- public/media/ — reusable images and small video files

A white Compass logo extracted from the existing Better Awaits commercial is included as a working test asset. For long-term use, add the original approved high-resolution or vector brand files when available.

## Populate the compliance folder

Download the existing PDFs, verify the currently approved versions, and save them in public/compliance/ using these filenames:

- information-about-brokerage-services.pdf — https://atxrealestate.com/information-about-brokerage-services.pdf
- consumer-protection-notice.pdf — https://atxrealestate.com/consumer-protection-notice.pdf

These files are not included in the starter package. Keep the current site links working until the new copies have been deployed and verified.

## Asset conventions

Use lowercase, hyphenated names. Give shared design assets versioned filenames when revisions could change existing designs. Keep verified, current compliance documents at their stable URLs. Never upload client files, private documents, credentials, API keys or confidential data.

Git does not track empty directories. The optional folders will appear in GitHub when their first files are added.
